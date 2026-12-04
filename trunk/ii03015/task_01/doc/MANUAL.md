# РАЗБОР ПРОЕКТА task_03 «ПИД-регулятор + модели объектов»

Лабораторная работа №3, вариант 6, Низамутдинов М. А., группа ИИ-30.
Документ объясняет **структуру проекта** и **каждую строку кода**: что строка делает
и зачем она нужна. Разбор идёт по файлам сверху вниз.

---

## ЧАСТЬ 1. СТРУКТУРА ПРОЕКТА

```
task_03/
├── CMakeLists.txt          # корневой сборочный скрипт (просто подключает src/)
├── Doxyfile                # конфиг генератора документации Doxygen
├── run_all.bat             # полный цикл: сборка → тесты → Doxygen
├── run_program.bat         # интерактивный запуск программы (сборка при необходимости)
├── MANUAL.md               # этот разбор
├── doc/
│   ├── readme.md           # отчёт по лабораторной работе
│   └── Screenshots/        # картинки (графики, вывод тестов) для отчёта
├── src/
│   ├── CMakeLists.txt      # сборка библиотеки otis_core, exe otis_task_03, тестов
│   ├── Model.h             # абстрактный базовый класс объекта управления
│   ├── Model1_6.h/.cpp     # линейная модель 3-го порядка (ЛР1, п.1.6)
│   ├── Model2_8.h/.cpp     # нелинейная модель (логистическая карта, ЛР1, п.2.8)
│   ├── Model3_10.h/.cpp    # модель-дифуравнение с шагом Эйлера (ЛР1, п.3.10)
│   ├── PIDController.h     # ПИД-регулятор (рекуррентная форма)
│   ├── StabilityAnalyzer.h/.cpp  # анализ устойчивости (критерий Шура)
│   ├── main.cpp            # меню, замкнутый контур, таблица, запись CSV
│   └── plot.py             # построение графиков по CSV (matplotlib)
└── test/
    ├── test_main.cpp       # точка входа тестового приложения (Google Test)
    └── test_pid.cpp        # 5 модульных тестов
```

**Логика связей между файлами:**

- `Model.h` — общий «контракт» (интерфейс) для всех трёх моделей. Благодаря ему
  `main.cpp` умеет работать с любой моделью через один указатель `Model*` и не
  знает, какая именно модель внутри.
- Три модели (`Model1_6`, `Model2_8`, `Model3_10`) наследуются от `Model` и
  реализуют свою формулу перехода `y(t) → y(t+1)`.
- `PIDController.h` — независимый класс, считает управление `u(t)` по ошибке.
- `StabilityAnalyzer` — вспомогательный класс, проверяет устойчивость линейной
  модели до старта (критерий Шура + поиск корней).
- `main.cpp` — «дирижёр»: собирает всё в замкнутый контур
  `объект ← u ← ПИД ← e = w − y`, ведёт таблицу и пишет CSV.
- `plot.py` читает CSV и рисует график.
- `test/` — независимые модульные тесты, проверяющие математику без запуска меню.

---

## ЧАСТЬ 2. РАЗБОР КОДА ПОСТРОЧНО

### 2.1. src/Model.h — абстрактный базовый класс

```cpp
#pragma once
```
Директива препроцессора: файл включается в сборку **один раз**, даже если его
подключили несколько раз. Защищает от повторного объявления класса (иначе —
ошибка «redefinition»).

```cpp
class Model
{
public:
```
Объявление класса `Model` — базового для всех моделей. `public:` — следующие
члены доступны снаружи.

```cpp
    virtual ~Model() = default;
```
**Виртуальный деструктор**. Нужен, потому что `main.cpp` хранит модель через
указатель на базовый класс `std::unique_ptr<Model>` и удаляет её через этот
указатель. Без `virtual` удалился бы только «кусок» базового класса — часть
`Model1_6`/`Model2_8`/`Model3_10` не была бы уничтожена (утечка/UB).
`= default` — компилятор сгенерирует пустое тело сам.

```cpp
    virtual double calculateNext(
        double y,
        double yPrev,
        double yPrev2,
        double u,
        double dt
    ) const = 0;
```
**Чисто виртуальная функция** (её «= 0» в конце) — «метод перехода объекта».
Каждая модель реализует свою формулу.

- `y` — текущее значение выхода `y(t)`;
- `yPrev` — `y(t−1)`; `yPrev2` — `y(t−2)` (нужны моделям с памятью, напр. 1.6);
- `u` — управление `u(t)`, пришедшее от регулятора;
- `dt` — шаг (для моделей-дифуравнений, напр. 3.10);
- `const` — метод не меняет сам объект модели;
- `= 0` — у базового класса реализации нет; объект `Model` напрямую создать нельзя.

Зачем: единый интерфейс позволяет `main.cpp` вызывать `plant->calculateNext(...)`
для любой модели, не проверяя её тип.

```cpp
    virtual const char* getName() const = 0;
};
```
**Чисто виртуальная** функция возврата человекочитаемого имени модели
(строка в стиле C, `const char*`). Используется в отчётах и тестах, чтобы
понять, какая модель активна. Здесь `const` тоже говорит «не меняю объект».

---

### 2.2. src/Model1_6.h — линейная модель 3-го порядка (объявление)

```cpp
#pragma once
```
Защита от повторного включения.

```cpp
#include "Model.h"
```
Подключает базовый класс, от которого наследуемся.

```cpp
class Model1_6 final : public Model
{
```
Класс `Model1_6` наследует `public Model`. Слово `final` = «от этого класса
нельзя наследовать» (модель закрыта для расширения — компилятор это проверяет).

```cpp
private:
    double a1;
    double a2;
    double a3;
    double b;
```
**Поля класса** — коэффициенты уравнения модели. `private` — снаружи их менять
нельзя, только через конструктор.

```cpp
public:

    Model1_6(double a1, double a2, double a3, double b);
```
Конструктор: принимает 4 коэффициента и запоминает их.

```cpp
    double calculateNext(double y, double yPrev, double yPrev2,
                         double u, double dt) const override;
```
**Переопределение** метода перехода. `override` — компилятор проверит, что мы
действительно переопределяем метод базового класса (защита от опечатки в
сигнатуре).

```cpp
    const char* getName() const override;
};
```
Переопределение имени модели.

---

### 2.3. src/Model1_6.cpp — реализация

```cpp
#include "Model1_6.h"
```
Подключает собственное объявление.

```cpp
Model1_6::Model1_6(double a1, double a2, double a3, double b)
    : a1(a1), a2(a2), a3(a3), b(b) {}
```
Конструктор. После двоеточия — **список инициализации**: поля `a1,a2,a3,b`
класса инициализируются значениями из параметров с теми же именами (слева —
поле класса, справа — аргумент). Тело пустое `{}`.

```cpp
double Model1_6::calculateNext(double y, double yPrev, double yPrev2,
                               double u, double ) const
{
```
Заголовок метода. Пятый параметр `dt` **не назван** (пустой) — эта модель
шаг не использует, поэтому имя не пишем, чтобы компилятор не выдал
предупреждение «unused parameter».

```cpp

    return a1 * y + a2 * yPrev + a3 * yPrev2 + b * u;
}
```
Сама формула модели:
`y(t+1) = a1·y(t) + a2·y(t−1) + a3·y(t−2) + b·u(t)`.
Первый член — реакция на текущее состояние, второй и третий — память (2 предыдущих
такта), последний — вклад управления. Возвращает следующее значение выхода.

```cpp
const char* Model1_6::getName() const
{
    return "Model 1.6 - Third-Order Dynamic System";
}
```
Возвращает имя модели (статическая строка, живёт всё время работы программы).

---

### 2.4. src/Model2_8.h — нелинейная модель (объявление)

```cpp
#pragma once
#include "Model.h"

class Model2_8 final : public Model
{
private:
    double a;
    double b;
    double c;

public:

    Model2_8(double a, double b, double c);

    double calculateNext(double y, double yPrev, double yPrev2,
                         double u, double dt) const override;

    const char* getName() const override;
};
```
Структура идентична `Model1_6.h`, только три коэффициента `a, b, c`.
Комментарии те же: `final` — запрет наследования, `private` — инкапсуляция
параметров, `override` — контроль сигнатуры.

---

### 2.5. src/Model2_8.cpp — реализация

```cpp
#include "Model2_8.h"
#include <cmath>
```
`<cmath>` подключаем ради функции `std::sin` (нужна в формуле).

```cpp
Model2_8::Model2_8(double a, double b, double c)
    : a(a), b(b), c(c) {}
```
Конструктор с инициализацией полей.

```cpp
double Model2_8::calculateNext(double y, double yPrev, double ,
                               double u, double ) const
{
```
Здесь **не названы** `yPrev2` и `dt` — модель их не использует (нет предупреждений
о неиспользуемых параметрах).

```cpp

    return a * y * (1.0 - y) + b * u + c * std::sin(yPrev * u);
}
```
Формула: `y(t+1) = a·y·(1−y) + b·u + c·sin(y(t−1)·u)`.
Первый член — **логистическая карта** (нелинейность, как в моделях хаоса),
второй — вклад управления, третий — синусоидальное возмущение, зависящее от
предыдущего выхода и управления.

```cpp
const char* Model2_8::getName() const
{
    return "Model 2.8 - Chaotic Logistic Map Disturbance";
}
```
Имя модели для отчётов/тестов.

---

### 2.6. src/Model3_10.h — модель-дифуравнение (объявление)

```cpp
#pragma once
#include "Model.h"

class Model3_10 final : public Model
{
private:
    double a;
    double b;

public:

    Model3_10(double a, double b);

    double calculateNext(double y, double yPrev, double yPrev2,
                         double u, double dt) const override;

    const char* getName() const override;
};
```
Как и предыдущие, но с двумя коэффициентами `a` и `b`. Комментарии — те же.

---

### 2.7. src/Model3_10.cpp — реализация

```cpp
#include "Model3_10.h"

Model3_10::Model3_10(double a, double b)
    : a(a), b(b) {}
```
Конструктор с инициализацией.

```cpp
double Model3_10::calculateNext(double y, double , double ,
                                double u, double dt) const
{
```
Не названы `yPrev` и `yPrev2` — эта модель памяти не имеет (только текущее `y`).
Параметр `dt` здесь **используется**.

```cpp

    return y + dt * (-a * y + b + u);
}
```
Это **явный метод Эйлера** для дифференциального уравнения
`dy/dt = −a·y + b + u`:
`y(t+1) = y(t) + dt·(−a·y(t) + b + u(t))`.
Скобка — правая часть дифуравнения (скорость изменения), умноженная на шаг `dt`.

```cpp
const char* Model3_10::getName() const
{
    return "Model 3.10 - Basic External Constant Offset";
}
```
Имя модели.

---

### 2.8. src/PIDController.h — ПИД-регулятор

```cpp
#pragma once

class PIDController
{
private:
    double Kp;
    double Ki;
    double Kd;
    double dt;
    double uMin;
    double uMax;
    double u_prev  = 0;
    double e_prev1 = 0;
    double e_prev2 = 0;
```
- `Kp, Ki, Kd` — коэффициенты пропорциональной, интегральной и
  дифференциальной составляющих;
- `dt` — шаг дискретизации;
- `uMin, uMax` — пределы актуатора (обрезка управления);
- `u_prev` — предыдущее управление `u(t−1)`; `= 0` — начальное значение «по
  умолчанию» (C++11, инициализация поля прямо в объявлении);
- `e_prev1` — ошибка `e(t−1)`; `e_prev2` — ошибка `e(t−2)`. Это **память**
  регулятора, нужна для рекуррентной формулы.

Все поля `private` — снаружи не меняются, чтобы нельзя было «сломать» логику.

```cpp
public:

    PIDController(double Kp, double Ki, double Kd, double dt, double uMin, double uMax)
        : Kp(Kp), Ki(Ki), Kd(Kd), dt(dt), uMin(uMin), uMax(uMax)
    {
    }
```
Конструктор: список инициализации заполняет 6 настроечных полей. Память
(`u_prev, e_prev1, e_prev2`) уже обнулена в объявлении, поэтому тело пустое.

```cpp
    double step(double w, double y)
    {
```
**Главный метод** — один такт работы регулятора. `w` — задание (уставка),
`y` — текущий выход объекта. Возвращает новое управление `u`.

```cpp
        const double e = w - y;
```
Ошибка регулирования `e(t) = w − y`. `const` — не будем менять.

```cpp
        const double dU = Kp * (e - e_prev1)
                        + Ki * e * dt
                        + (Kd / dt) * (e - 2.0 * e_prev1 + e_prev2);
```
**Приращение управления** (рекуррентная форма, «алгоритм скорости»):

- `Kp * (e − e_prev1)` — P-часть: реагирует на **изменение** ошибки;
- `Ki * e * dt` — I-часть: накопление (интеграл) ошибки;
- `(Kd/dt) * (e − 2·e_prev1 + e_prev2)` — D-часть: вторая разность ошибки
  (дискретный аналог второй производной), «предсказывает» и притормаживает.

```cpp
        double u = u_prev + dU;
```
Новое управление = предыдущее + приращение.

```cpp
        if (u > uMax) u = uMax;
        else if (u < uMin) u = uMin;
```
**Обрезка (clamp)** в пределы `[uMin, uMax]`. Учитывает физику актуатора и
заодно работает как простейший **anti-windup** — интегральная часть не
«наматывается» за пределами реального диапазона.

```cpp
        e_prev2 = e_prev1;
        e_prev1 = e;
        u_prev = u;
```
**Сдвиг памяти**: старое `e(t−1)` уходит в `e(t−2)`, текущее `e` становится
`e(t−1)`, запоминаем новое `u`. Без этого на следующем такте формулы считались
бы неверно.

```cpp
        return u;
    }
```
Возвращаем управление для подачи на объект.

```cpp
    void reset()
    {
        u_prev = 0;
        e_prev1 = 0;
        e_prev2 = 0;
    }
};
```
`reset()` обнуляет всю память регулятора — удобно для повторного запуска
(используется в тестах: после сброса первый такт считается «с чистого листа»).

---

### 2.9. src/StabilityAnalyzer.h — анализ устойчивости (объявление)

```cpp
#pragma once

#include <complex>
#include <iosfwd>
#include <string>
#include <vector>
```
`<complex>` — комплексные числа (корни многочлена), `<iosfwd`> — лёгкое
объявление `std::ostream` (без тяжёлого `<iostream>`), `<string>`, `<vector>`.

```cpp
enum class StabilityVerdict
{
    Stable,
    Marginal,
    Unstable
};
```
**Перечисление с классом** — три возможных вердикта: устойчива, на границе,
неустойчива. `class` запрещает неявное сравнение с числами (безопаснее).

```cpp
struct StabilityReport
{
    std::string modelName;
    std::vector<double> coefficients;
    std::vector<std::complex<double>> roots;
    double spectralRadius = 0.0;
    StabilityVerdict verdict = StabilityVerdict::Stable;
};
```
**Структура-отчёт**: имя модели, коэффициенты многочлена, корни, спектральный
радиус (максимум |z|), итоговый вердикт. Значения по умолчанию заданы прямо тут.

```cpp
class StabilityAnalyzer
{
public:

    static std::vector<std::complex<double>> findRoots(const std::vector<double>& coefficients);

    static StabilityVerdict schurVerdict(const std::vector<double>& coefficients);

    static bool isStable(const std::vector<double>& coefficients);

    static bool needsWarning(const StabilityReport& report);

    static double spectralRadius(const std::vector<std::complex<double>>& roots);

    static StabilityReport analyzeModel1_6(double a1, double a2, double a3);

    static std::vector<double> characteristicPolynomial1_6(double a1, double a2, double a3);

    static bool isMarginallyStable(const std::vector<double>& coefficients);

    static std::string describe(const StabilityReport& report);

    static std::string warningText(const StabilityReport& report);

    static bool printWarningIfNeeded(const StabilityReport& report, std::ostream& os);
};
```
Все методы `static` — это «сервисная» логика, не требует объекта-экземпляра:
вызываем как `StabilityAnalyzer::isStable(...)`. Каждый метод:

- `findRoots` — найти корни многочлена;
- `schurVerdict` — вердикт по критерию Шура;
- `isStable` — быстрый вопрос «устойчиво?»;
- `needsWarning` — нужен ли пользователю предупреждающий вопрос;
- `spectralRadius` — максимум модуля корней;
- `analyzeModel1_6` — собрать полный отчёт для модели 1.6;
- `characteristicPolynomial1_6` — построить характеристический многочлен;
- `isMarginallyStable` — «на границе?»;
- `describe` — текстовая расшифровка отчёта;
- `warningText` — текст предупреждения;
- `printWarningIfNeeded` — напечатать предупреждение в поток (если нужно).

---

### 2.10. src/StabilityAnalyzer.cpp — реализация

```cpp
#include "StabilityAnalyzer.h"

#include <algorithm>
#include <cmath>
#include <iomanip>
#include <ostream>
#include <sstream>
```
Подключаем свой заголовок и нужные утилиты: `<algorithm>` (`std::max`),
`<cmath>` (`std::abs`, `std::sqrt`), `<iomanip>` (формат вывода),
`<ostream>` (реальный `std::ostream` для печати), `<sstream>` (сборка строк).

```cpp
namespace
{
```
**Анонимный namespace** — всё, что внутри, видно только в этом .cpp (внутренние
утилиты, не «протекают» наружу).

```cpp
std::complex<double> evaluate(const std::vector<double>& coefficients,
                              std::complex<double> z)
{
    std::complex<double> result(0.0, 0.0);
    for (std::size_t i = coefficients.size(); i-- > 0;)
        result = result * z + coefficients[i];
    return result;
}
```
**Вычисление многочлена в точке z** по схеме Горнера (с конца массива, т.е. от
старшей степени). Быстро и без возведения в степень. Это значение нужно для
численного метода поиска корней.

```cpp
std::vector<std::complex<double>> durandKerner3(const std::vector<double>& coefficients)
{
    std::vector<std::complex<double>> roots(3);
```
Функция ищет **3 корня** методом Дюрана–Кернера (итерационный метод для
многочленов). Вектор на 3 корня.

```cpp
    const std::complex<double> seed(0.4, 0.9);
    std::complex<double> current(1.0, 0.0);
    for (int i = 0; i < 3; ++i)
    {
        roots[i] = current;
        current *= seed;
    }
```
Задаём **начальные приближения**: `seed = 0.4 + 0.9i` (комплексное число с
модулем ≈0.98), стартуем с `1` и на каждом шаге умножаем на `seed`. Так три
стартовые точки равномерно «разбросаны» по кругу — метод сходится устойчиво.

```cpp
    const double leading = coefficients.back();
    for (int iteration = 0; iteration < 1000; ++iteration)
    {
        double maxDelta = 0.0;
        for (int i = 0; i < 3; ++i)
        {
            const std::complex<double> numerator = evaluate(coefficients, roots[i]) / leading;
            std::complex<double> denominator(1.0, 0.0);
            for (int j = 0; j < 3; ++j)
                if (j != i)
                    denominator *= (roots[i] - roots[j]);

            const std::complex<double> delta = numerator / denominator;
            roots[i] -= delta;
            maxDelta = std::max(maxDelta, std::abs(delta));
        }

        if (maxDelta < 1e-12)
            break;
    }
```
Тело метода Дюрана–Кернера:
- `leading` — старший коэффициент (делим на него, чтобы привести многочлен к виду
  со старшим коэффициентом 1);
- для каждого корня считаем поправку `delta = p(z_i) / ∏(z_i − z_j)` (числитель —
  значение многочлена, знаменатель — произведение разностей со «своими» корнями);
- вычитаем поправку из корня (`roots[i] -= delta`);
- `maxDelta` — максимальная поправка во всех корнях, показывает, насколько
  приближение ещё сдвинулось;
- цикл до 1000 итераций; если поправка стала `< 1e-12` (практически ноль) —
  выходим (`break`) раньше.

```cpp
    return roots;
}
```
Возвращаем найденные корни.

```cpp
std::string verdictName(StabilityVerdict verdict)
{
    switch (verdict)
    {
    case StabilityVerdict::Stable:   return "STABLE";
    case StabilityVerdict::Marginal: return "MARGINAL";
    case StabilityVerdict::Unstable: return "UNSTABLE";
    }
    return "UNKNOWN";
}
```
Преобразует вердикт-перечисление в текст для отчёта. Последний `return` —
защита на случай «неизвестного» значения.

```cpp
std::string formatComplex(std::complex<double> value)
{
    std::ostringstream out;
    out << std::fixed << std::setprecision(6);
    out << value.real();
    if (std::abs(value.imag()) >= 1e-12)
        out << (value.imag() >= 0.0 ? " + " : " - ") << std::abs(value.imag()) << "i";
    return out.str();
}
```
**Красивый вывод комплексного числа**: `ostringstream` — поток в строку.
Фиксированный формат, 6 знаков после запятой. Печатаем вещественную часть,
и только если мнимая часть не «почти ноль» — печатаем знак и модуль мнимой
части с буквой `i`. Так корни выглядят как `0.874095` и `-0.237047 + 0.241273i`.

```cpp
}
```
Конец анонимного namespace.

```cpp
std::vector<std::complex<double>> StabilityAnalyzer::findRoots(
    const std::vector<double>& coefficients)
{
```
Начало реализации `findRoots`.

```cpp
    std::vector<double> poly = coefficients;
    while (poly.size() > 1 && poly.back() == 0.0)
        poly.pop_back();
```
Копируем коэффициенты и **убираем ведущие нули** (старшие коэффициенты, равные
нулю) — чтобы правильно определить фактическую степень многочлена. Пока элементов
больше одного и последний ноль — удаляем его.

```cpp
    const std::size_t degree = poly.size() - 1;
```
Степень многочлена = число коэффициентов − 1.

```cpp
    if (degree == 0)
        return {};
```
Степень 0 (константа) — корней нет, возвращаем пустой вектор.

```cpp
    if (degree == 1)
    {

        return { std::complex<double>(-poly[0] / poly[1], 0.0) };
    }
```
**Линейный случай** `c1·z + c0 = 0` → `z = −c0/c1`. Возвращаем один корень.

```cpp
    if (degree == 2)
    {

        const double c0 = poly[0];
        const double c1 = poly[1];
        const double c2 = poly[2];
        const double discriminant = c1 * c1 - 4.0 * c2 * c0;
```
**Квадратный случай**: выписываем коэффициенты, считаем дискриминант
`D = c1² − 4·c2·c0`.

```cpp
        const std::complex<double> sqrtD =
            discriminant >= 0.0
                ? std::complex<double>(std::sqrt(discriminant), 0.0)
                : std::complex<double>(0.0, std::sqrt(-discriminant));
```
Корень из дискриминанта: если `D ≥ 0` — действительный, иначе — чисто мнимый
(работаем в комплексных числах, поэтому всегда можно).

```cpp
        return {
            (-c1 + sqrtD) / (2.0 * c2),
            (-c1 - sqrtD) / (2.0 * c2)
        };
    }
```
Классическая формула корней квадратного уравнения — два корня.

```cpp
    if (degree == 3)
        return durandKerner3(poly);

    return {};
}
```
Для **степени 3** — численный метод Дюрана–Кернера. Для более высоких степеней
(у нас такого нет) — пустой вектор.

```cpp
StabilityVerdict StabilityAnalyzer::schurVerdict(const std::vector<double>& coefficients)
{
    std::vector<double> p = coefficients;

    while (p.size() > 1 && p.back() == 0.0)
        p.pop_back();

    if (p.size() <= 1)
        return StabilityVerdict::Stable;
```
Начало **критерия Шура** (проверка «все корни внутри единичного круга»).
Копируем коэффициенты, убираем ведущие нули. Если многочлен не выше нулевой
степени — считаем устойчивым.

```cpp
    const double leading = p.back();
    for (double& value : p)
        value /= leading;
```
Нормируем многочлен: делим все коэффициенты на старший. Дальше критерий требует
именно нормированного вида.

```cpp
    std::size_t n = p.size() - 1;
    bool onBoundary = false;
```
`n` — текущая степень; `onBoundary` — флаг «корень(и) лежат ровно на границе
круга |z| = 1».

```cpp
    while (n >= 1)
    {
        const double a0 = p.front();
        const double an = p[n];
        const double absA0 = std::abs(a0);
        const double absAn = std::abs(an);
        const double eps = 1e-12 * std::max(1.0, absAn);
```
Основной цикл Шура. На каждом шаге берём свободный член `a0` и старший `an`,
их модули, и допуск `eps` (малая погрешность, масштабированная).

```cpp
        if (absA0 > absAn + eps)
            return StabilityVerdict::Unstable;
```
Первое условие Шура: если `|a0| > |an|` — корень вне круга → **неустойчива**.

```cpp
        if (std::abs(absA0 - absAn) <= eps)
            onBoundary = true;
```
Если модули почти равны — замечаем признак «на границе» (запомним в флаг).

```cpp
        const double denominator = an * an - a0 * a0;
        if (!(denominator > 0.0))
            return onBoundary ? StabilityVerdict::Marginal : StabilityVerdict::Unstable;
```
Если знаменатель не положителен, дальнейшее преобразование невозможно: вердикт —
`Marginal` (если граница) либо `Unstable`.

```cpp
        std::vector<double> q(n);
        for (std::size_t k = 1; k <= n; ++k)
            q[k - 1] = (an * p[k] - a0 * p[n - k]) / denominator;

        p = std::move(q);
        n = p.size() - 1;
    }
```
**Рекурсия Шура**: строим новый многочлен `q` меньшей степени по формуле
`q[k−1] = (an·p[k] − a0·p[n−k]) / (an² − a0²)`. `std::move` — переносим без
копирования. Степень уменьшается на 1, цикл продолжается.

```cpp
    return onBoundary ? StabilityVerdict::Marginal : StabilityVerdict::Stable;
}
```
Цикл дошёл до конца без нарушений: если граница была — `Marginal`, иначе `Stable`.

```cpp
bool StabilityAnalyzer::isStable(const std::vector<double>& coefficients)
{
    return schurVerdict(coefficients) == StabilityVerdict::Stable;
}
```
Короткий вопрос «устойчив ли многочлен?» через вердикт Шура.

```cpp
bool StabilityAnalyzer::needsWarning(const StabilityReport& report)
{
    return report.verdict != StabilityVerdict::Stable;
}
```
Нужно ли предупреждать пользователя: да, если вердикт не `Stable` (т.е. Marginal
или Unstable).

```cpp
double StabilityAnalyzer::spectralRadius(const std::vector<std::complex<double>>& roots)
{
    double radius = 0.0;
    for (const std::complex<double>& root : roots)
        radius = std::max(radius, std::abs(root));
    return radius;
}
```
**Спектральный радиус** — максимум модулей корней. По нему судят об устойчивости
(`< 1` — устойчиво).

```cpp
bool StabilityAnalyzer::isMarginallyStable(const std::vector<double>& coefficients)
{
    return schurVerdict(coefficients) == StabilityVerdict::Marginal;
}
```
Проверка «на границе устойчивости».

```cpp
std::vector<double> StabilityAnalyzer::characteristicPolynomial1_6(double a1, double a2, double a3)
{

    return { -a3, -a2, -a1, 1.0 };
}
```
Характеристический многочлен модели 1.6. Из
`y(t+1) = a1·y + a2·y(t−1) + a3·y(t−2)` подстановкой `z`-преобразования
получаем `z³ − a1·z² − a2·z − a3 = 0`, т.е. коэффициенты
`[−a3, −a2, −a1, 1]` (от младшей степени к старшей).

```cpp
StabilityReport StabilityAnalyzer::analyzeModel1_6(double a1, double a2, double a3)
{

    const std::vector<double> poly = { -a3, -a2, -a1, 1.0 };

    StabilityReport report;
    report.modelName = "Model 1.6 (linear, order 3)";
    report.coefficients = poly;
    report.roots = findRoots(poly);
    report.verdict = schurVerdict(poly);

    double radius = 0.0;
    for (const std::complex<double>& root : report.roots)
        radius = std::max(radius, std::abs(root));
    report.spectralRadius = radius;

    return report;
}
```
Собирает **полный отчёт**: имя, коэффициенты, корни (численно), вердикт (Шур),
спектральный радиус (вручную из корней). Возвращает структуру.

```cpp
std::string StabilityAnalyzer::describe(const StabilityReport& report)
{
    std::ostringstream out;
    out << "Модель: " << report.modelName << '\n';
```
Начало текстового описания: собираем строку в `ostringstream`, выводим имя модели.

```cpp
    out << "Характеристическое уравнение: ";
    for (std::size_t i = 0; i < report.coefficients.size(); ++i)
    {
        if (i != 0)
            out << " + ";
        out << std::showpos << report.coefficients[i] << std::noshowpos
            << "*z^" << i;
    }
    out << " = 0\n";
```
Печатаем многочлен: для каждого коэффициента — знак (перед всеми, кроме первого,
ставим ` + `; `showpos` печатает `+` у положительных чисел) и `*z^i`. Завершаем
`= 0`.

```cpp
    out << "Корни:";
    for (const std::complex<double>& root : report.roots)
        out << "\n  z = " << formatComplex(root)
            << "   (|z| = " << std::fixed << std::setprecision(6) << std::abs(root) << ')';
    out << "\nВердикт (критерий Шура): " << verdictName(report.verdict) << '\n';
    return out.str();
}
```
Выводим все корни (через `formatComplex`) и их модули, затем вердикт. Возвращаем
готовую строку через `.str()`.

```cpp
std::string StabilityAnalyzer::warningText(const StabilityReport& report)
{
    if (report.verdict == StabilityVerdict::Stable)
        return {};
```
Если система устойчива — предупреждать не о чем, возвращаем пустую строку.

```cpp
    std::ostringstream out;
    out << "WARNING: ";
    if (report.verdict == StabilityVerdict::Marginal)
    {
        out << "система на границе устойчивости (|z|max = 1):\n"
               "         колебания не затухают, численное решение может \"уплывать\".\n";
    }
    else
    {
        out << "система НЕУСТОЙЧИВА (|z|max > 1):\n"
               "         решение будет расходящимся, результаты симуляции не имеют смысла.\n";
    }
```
Формируем текст предупреждения: отдельный вариант для границы и для
неустойчивости.

```cpp
    out << "         Модель: " << report.modelName << '\n';
    out << "         |z|max = " << std::fixed << std::setprecision(6)
        << report.spectralRadius << '\n';

    out << "         Корни характеристического уравнения:";
    for (const std::complex<double>& root : report.roots)
        out << "\n           z = " << formatComplex(root) << "   (|z| = "
            << std::fixed << std::setprecision(6) << std::abs(root) << ')';
    return out.str();
}
```
Дописываем имя модели, спектральный радиус и список корней. Возвращаем строку.

```cpp
bool StabilityAnalyzer::printWarningIfNeeded(const StabilityReport& report, std::ostream& os)
{
    if (report.verdict == StabilityVerdict::Stable)
    {
        os << "Проверка устойчивости: система устойчива.\n";
        return false;
    }
```
Печатает предупреждение в заданный поток. Если устойчива — короткая фраза и
`false` (предупреждения не было).

```cpp
    os << "\n============================================================\n";
    os << "WARNING: система НЕУСТОЙЧИВА";
    if (report.verdict == StabilityVerdict::Marginal)
        os << " (на границе |z| = 1)";
    os << ":\n";
    os << "         решение будет расходящимся, результаты симуляции не имеют смысла.\n";
    os << "         Модель: " << report.modelName << '\n';
    os << "         Корни характеристического уравнения:";
    for (const std::complex<double>& root : report.roots)
        os << "\n           z = " << formatComplex(root) << "   (|z| = "
           << std::fixed << std::setprecision(6) << std::abs(root) << ')';
    os << "\n============================================================\n\n";
    return true;
}
```
**Рамка** из `=` вокруг предупреждения — чтобы бросалось в глаза. Печатаем
вердикт, пояснение, модель и корни. Возвращаем `true` (предупреждение выведено —
в `main.cpp` это сигнал спросить `Y/N`).

---

### 2.11. src/main.cpp — сборка контура и интерфейс

```cpp
#include <cmath>
#include <cstdio>
#include <fstream>
#include <iomanip>
#include <iostream>
#include <memory>
#include <string>
#include <vector>

#include "Model.h"
#include "Model1_6.h"
#include "Model2_8.h"
#include "Model3_10.h"
#include "PIDController.h"
#include "StabilityAnalyzer.h"
```
Стандартные заголовки: `cmath` (`std::fabs`), `cstdio` (`std::remove`),
`fstream` (CSV-файл), `iomanip` (`setw`, `fixed`), `iostream` (ввод-вывод),
`memory` (`unique_ptr`), `string`, `vector`. Плюс наши собственные заголовки.

```cpp
double checkInputDouble(const std::string& text);
int checkInputInt(const std::string& text, int minVal, int maxVal);
std::unique_ptr<Model> createPlant(int userChoice, double& plantDt);
PIDController createPid();
void selectMode(int& mode, int& n, double& eps);
void simulate(Model& plant, PIDController& pid, double w, int mode, int n,
              double eps, double plantDt, std::ofstream& file);
```
**Предварительные объявления (прототипы)** наших функций — чтобы `main()` мог
их вызывать, даже если тела описаны ниже в файле.

```cpp
int main()
{
```
Точка входа программы.

```cpp
    std::remove("pid_result.csv");
```
Удаляем старый CSV перед новым прогоном, чтобы файл не «дописывал» прошлые
данные (иначе график смешается).

```cpp
    std::cout << "Choose controlled plant:" << std::endl;
    std::cout << " 1 - Model 1.6  (linear, 3rd order)" << std::endl;
    std::cout << " 2 - Model 2.8  (nonlinear logistic map)" << std::endl;
    std::cout << " 3 - Model 3.10 (differential equation, Euler)" << std::endl;
    const int userChoice = checkInputInt("Your choice: ", 1, 3);
```
Печатаем меню выбора объекта управления и считываем выбор (целое 1..3).

```cpp
    double plantDt = 1.0;
    std::unique_ptr<Model> plant = createPlant(userChoice, plantDt);
```
`plantDt` — шаг объекта (нужен только модели 3.10, по умолчанию 1).
Создаём объект управления через фабрику `createPlant`; храним как
`unique_ptr<Model>` (умный указатель: сам освободит память при выходе).

```cpp
    if (!plant)
    {
        std::cout << "Simulation cancelled." << std::endl;
        return 1;
    }
```
Если пользователь отказался моделировать неустойчивый объект (фабрика вернула
`nullptr`) — выходим с кодом 1.

```cpp
    PIDController pid = createPid();
```
Создаём ПИД-регулятор (спрашиваем коэффициенты).

```cpp
    const double w = checkInputDouble("Target value w (setpoint) = ");
```
Считываем задание `w`.

```cpp
    int mode = 1;
    int n = 0;
    double eps = 0.0;
    selectMode(mode, n, eps);
```
Переменные режима: `mode` (1 — n тактов, 2 — до |e|<eps), `n`, `eps`.
Заполняем их через `selectMode`.

```cpp
    std::cout << std::setw(5)  << "t"
              << std::setw(12) << "w"
              << std::setw(12) << "e(t)"
              << std::setw(12) << "u(t)"
              << std::setw(12) << "y(t)" << std::endl;
    std::cout << std::string(53, '-') << std::endl;
```
Печатаем **шапку таблицы** (колонки шириной 5 и по 12 символов) и линию из 53
дефисов. Это требование методички — вывод строго таблицей `t, w, e, u, y`.

```cpp
    std::ofstream file("pid_result.csv");
    if (!file)
    {
        std::cout << "Error: cannot create pid_result.csv" << std::endl;
        return 1;
    }
```
Открываем CSV на запись. Если не получилось — сообщение и выход.

```cpp
    file << "t;w;e;u;y;y_open" << std::endl;
    file << std::fixed << std::setprecision(4);
```
Строка-заголовок CSV (разделитель `;`, чтобы `plot.py` читал численно), затем
формат: фиксированная точка, 4 знака.

```cpp
    simulate(*plant, pid, w, mode, n, eps, plantDt, file);
    file.close();
```
Запускаем симуляцию (передаём объект по ссылке `*plant`), затем закрываем файл,
чтобы данные гарантированно записались на диск.

```cpp
    std::cout << std::endl << "Data saved to pid_result.csv" << std::endl;
    std::cout << "Run 'python plot.py' to draw graphs." << std::endl;
    return 0;
}
```
Итоговые сообщения и нормальный код возврата 0.

```cpp
std::unique_ptr<Model> createPlant(int userChoice, double& plantDt)
{
    switch (userChoice)
    {
    case 1:
    {
```
**Фабрика объектов** — создаёт модель по номеру. `plantDt` — по ссылке, т.к.
модель 3.10 его изменяет.

```cpp
        std::cout << "Model 1.6: y(t+1) = a1*y(t) + a2*y(t-1) + a3*y(t-2) + b*u(t)" << std::endl;
        const double a1 = checkInputDouble("a1 = ");
        const double a2 = checkInputDouble("a2 = ");
        const double a3 = checkInputDouble("a3 = ");
        const double b  = checkInputDouble("b  = ");
        std::cout << std::endl;
```
Печатаем формулу модели 1.6 и считываем 4 коэффициента.

```cpp
        const StabilityReport report = StabilityAnalyzer::analyzeModel1_6(a1, a2, a3);
        std::cout << StabilityAnalyzer::describe(report) << std::endl;
```
**Проверка устойчивости** (модуль из ЛР2): строим отчёт и печатаем его.

```cpp
        if (StabilityAnalyzer::needsWarning(report))
        {
            std::cout << StabilityAnalyzer::warningText(report) << std::endl;
            std::cout << "Simulate unstable plant? (Y/N): ";
            std::string answer;
            std::cin >> answer;
            if (!(answer == "y" || answer == "Y"))
                return nullptr;
        }
        return std::make_unique<Model1_6>(a1, a2, a3, b);
    }
```
Если система не устойчива: печатаем предупреждение и **спрашиваем пользователя**.
Ответ не `y/Y` → возвращаем `nullptr` (отмена). Иначе создаём объект
`Model1_6` и возвращаем умный указатель.

```cpp
    case 2:
    {
        std::cout << "Model 2.8: y(t+1) = a*y(t)*(1 - y(t)) + b*u(t) + c*sin(y(t-1)*u(t))" << std::endl;
        const double a = checkInputDouble("a = ");
        const double b = checkInputDouble("b = ");
        const double c = checkInputDouble("c = ");
        return std::make_unique<Model2_8>(a, b, c);
    }
```
Модель 2.8: формула, три коэффициента, сразу создаём и возвращаем объект
(устойчивость для нелинейной модели не проверяется).

```cpp
    case 3:
    {
        std::cout << "Model 3.10: dy/dt = -a*y + b + u" << std::endl;
        const double a = checkInputDouble("a = ");
        const double b = checkInputDouble("b = ");
        while (true)
        {
            plantDt = checkInputDouble("plant dt (Euler step) = ");
            if (plantDt > 0) break;
            std::cout << "dt must be positive!" << std::endl;
        }
        return std::make_unique<Model3_10>(a, b);
    }
```
Модель 3.10: формула, коэффициенты `a, b`, затем **цикл ввода шага** `dt` —
пока не введено положительное число. Создаём `Model3_10` (шаг `dt` помнится
отдельно в `plantDt`).

```cpp
    default:
        return nullptr;
    }
}
```
На всякий случай (выбор вне 1..3) — вернуть `nullptr`.

```cpp
PIDController createPid()
{
    std::cout << std::endl << "PID controller settings:" << std::endl;
    const double Kp = checkInputDouble("Kp = ");
    const double Ki = checkInputDouble("Ki = ");
    const double Kd = checkInputDouble("Kd = ");
```
Считываем три коэффициента ПИД.

```cpp
    double dt;
    while (true)
    {
        dt = checkInputDouble("dt (sampling step) = ");
        if (dt > 0) break;
        std::cout << "dt must be positive!" << std::endl;
    }
```
Шаг дискретизации — только положительный (иначе деление на ноль в D-части).

```cpp
    double uMin;
    double uMax;
    while (true)
    {
        uMin = checkInputDouble("PID uMin = ");
        uMax = checkInputDouble("PID uMax = ");
        if (uMin < uMax) break;
        std::cout << "uMin must be less than uMax!" << std::endl;
    }
    return PIDController(Kp, Ki, Kd, dt, uMin, uMax);
}
```
Пределы актуатора: требуем `uMin < uMax`. Возвращаем готовый объект регулятора.

```cpp
void selectMode(int& mode, int& n, double& eps)
{
    std::cout << "Choose simulation mode:" << std::endl;
    std::cout << " 1 - fixed number of steps (n)" << std::endl;
    std::cout << " 2 - until |e| < eps (steady state)" << std::endl;
    mode = checkInputInt("Your choice: ", 1, 2);
    if (mode == 1)
    {
        n = checkInputInt("Input number of steps (n): ", 1, 100000);
    }
    else
    {
        while (true)
        {
            eps = checkInputDouble("eps (target accuracy) = ");
            if (eps > 0) break;
            std::cout << "eps must be positive!" << std::endl;
        }
        n = 100000;
    }
}
```
**Выбор режима.** Параметры передаются по ссылке (`int&`, `double&`) — значит
изменения видны в `main`.
- Режим 1: спрашиваем число тактов `n` (1..100000);
- Режим 2: спрашиваем порог `eps` (положительный), а `n` ставим в 100000 —
  это **предохранительный лимит**, чтобы цикл не был бесконечным, если сходимости
  нет.

```cpp
void simulate(Model& plant, PIDController& pid, double w, int mode, int n,
              double eps, double plantDt, std::ofstream& file)
{

    std::vector<double> errs;
    std::vector<double> ctrls;
    std::vector<double> outs;
```
**Симуляция.** Три вектора для накопления истории ошибок `e`, управлений `u` и
выходов `y` — потом всё это уйдёт в CSV.

```cpp
    double y = 0.0;
    double yPrev = 0.0;
    double yPrev2 = 0.0;
    bool reached = false;
```
Начальные условия: объект стартует с нуля; `yPrev`, `yPrev2` — история (для
моделей с памятью). `reached` — флаг «в режиме 2 цель достигнута».

```cpp
    for (int t = 0; t < n; ++t)
    {
        const double e = w - y;
        const double u = pid.step(w, y);
        const double nextY = plant.calculateNext(y, yPrev, yPrev2, u, plantDt);
        yPrev2 = yPrev;
        yPrev = y;
        y = nextY;
```
**Главный цикл** — сердце замкнутого контура:
1. `e = w − y` — ошибка;
2. `u = pid.step(w, y)` — регулятор считает управление;
3. `nextY = plant.calculateNext(...)` — объект отрабатывает управление;
4. сдвиг истории (`yPrev2 ← yPrev ← y`) и обновление `y = nextY`.

```cpp
        std::cout << std::setw(5)  << t
                  << std::setw(12) << std::fixed << std::setprecision(4) << w
                  << std::setw(12) << e
                  << std::setw(12) << u
                  << std::setw(12) << y << std::endl;
```
**Строка таблицы** для такта `t`: `t, w, e, u, y` в тех же колонках, что и шапка.

```cpp
        errs.push_back(e);
        ctrls.push_back(u);
        outs.push_back(y);
```
Сохраняем значения такта в историю.

```cpp
        if (mode == 2 && std::fabs(e) < eps)
        {
            reached = true;
            std::cout << std::endl;
            std::cout << "Steady state reached: |e| < " << std::fixed
                      << std::setprecision(4) << eps << " in " << (t + 1)
                      << " steps." << std::endl;
            break;
        }
    }
```
**Режим 2**: как только модуль ошибки стал меньше `eps` — печатаем сообщение
(на каком такте сходилось) и выходим из цикла. `t + 1` — потому что нумерация с
нуля, а считаем число сделанных тактов.

```cpp
    std::vector<double> openOut;
    {
        double yo = 0.0;
        double yoPrev = 0.0;
        double yoPrev2 = 0.0;
        for (std::size_t t = 0; t < outs.size(); ++t)
        {
            const double nextY =
                plant.calculateNext(yo, yoPrev, yoPrev2, 1.0, plantDt);
            yoPrev2 = yoPrev;
            yoPrev = yo;
            yo = nextY;
            openOut.push_back(yo);
        }
    }
```
**Второй прогон «без регулятора»** (открытый контур) — для сравнения на графике.
Отдельные локальные переменные `yo, yoPrev, yoPrev2`, чтобы не испортить
основной расчёт. Управление фиксировано `u = 1.0` (единичный скачок). Блок в
фигурных скобках `{ ... }` — чтобы «историю» открытого контура не путать с
основной. Результат кладём в `openOut`.

```cpp
    for (std::size_t t = 0; t < outs.size(); ++t)
    {
        file << t << ";" << w << ";" << errs[t] << ";" << ctrls[t]
             << ";" << outs[t] << ";" << openOut[t] << std::endl;
    }
```
**Запись CSV**: по одной строке на такт, шесть полей через `;`:
`t; w; e; u; y; y_open` (последнее — выход открытого контура).

```cpp
    if (mode == 2 && !reached)
    {
        std::cout << std::endl;
        std::cout << "WARNING: |e| >= " << std::fixed << std::setprecision(4)
                  << eps << " within the step limit." << std::endl;
    }
}
```
В режиме 2, если за отведённые такты сходимости так и не было — честно
предупреждаем пользователя.

```cpp
double checkInputDouble(const std::string& text)
{
    double x;
    while (true)
    {
        std::cout << text;
        if (std::cin >> x) return x;
        std::cin.clear();
        std::cin.ignore(10000, '\n');
        std::cout << "Incorrect input! Try another number." << std::endl;
    }
}
```
**Надёжный ввод числа**. Печатаем приглашение `text`, пробуем прочитать.
- Успех — возвращаем значение.
- Ошибка (ввели букву) — `clear()` снимает флаг ошибки потока,
  `ignore(10000, '\n')` выбрасывает «мусор» до конца строки, печатаем подсказку
  и повторяем. Так программа не зацикливается на плохом вводе.

```cpp
int checkInputInt(const std::string& text, int minVal, int maxVal)
{
    int x;
    while (true)
    {
        std::cout << text;
        if ((std::cin >> x) && x >= minVal && x <= maxVal) return x;
        std::cin.clear();
        std::cin.ignore(10000, '\n');
        std::cout << "Enter integer from " << minVal << " to " << maxVal << "!" << std::endl;
    }
}
```
То же для целого, но с проверкой **диапазона** `[minVal, maxVal]`: подходит —
возвращаем, иначе — та же очистка буфера и повтор. Используется для меню и числа
тактов.

---

### 2.12. src/plot.py — построение графиков

```python
import csv

import matplotlib.pyplot as plt
```
Подключаем модуль `csv` (чтение CSV) и `matplotlib` (графики) под коротким
именем `plt`.

```python
def to_float(s):
    return float(s.replace(",", "."))
```
Хелпер: превращает строку в число, заменяя десятичную запятую на точку (на случай
разных локалей). Это делает чтение устойчивым.

```python
t, w, u, y, y_open = [], [], [], [], []
```
Пять пустых списков под столбцы: время/такт, задание, управление, выход, выход
без регулятора.

```python
with open("pid_result.csv", encoding="utf-8") as f:
    reader = csv.reader(f, delimiter=";")
    next(reader)
    for row in reader:
        if not row:
            continue
        t.append(int(row[0]))
        w.append(to_float(row[1]))
        u.append(to_float(row[3]))
        y.append(to_float(row[4]))
        y_open.append(to_float(row[5]))
```
Открываем CSV (UTF-8), `csv.reader` с разделителем `;`. `next(reader)` —
пропускаем строку-заголовок. В цикле: пустые строки игнорируем, иначе читаем
нужные столбцы (`e` со столбцом 2 намеренно пропущен — он не рисуется).

```python
fig, ax = plt.subplots(figsize=(9, 6))
```
Создаём фигуру 9×6 дюймов и оси `ax`.

```python
ax.plot(t, y_open, "g-", linewidth=1.6,
        label="объект без регулятора (открытый контур)")
ax.plot(t, y, "b-o", markersize=3, label="y(t) — регулируемая величина")
ax.plot(t, u, "r-", linewidth=1.6, label="u(t) — управляющее воздействие")
ax.plot(t, w, "k--", linewidth=1.0, label="w — задание (уставка)")
```
Четыре кривые: зелёная — открытый контур, синяя с маркерами — `y(t)`, красная —
`u(t)`, чёрный пунктир — уставка `w`. У каждой — подпись `label`.

```python
ax.set_xlabel("t (номер такта)")
ax.set_ylabel("y, u, w")
ax.set_title("Переходный процесс (ПИД-регулятор)")
ax.grid(True)
ax.legend()
```
Подписи осей, заголовок, сетка, легенда.

```python
plt.tight_layout()
plt.savefig("graph.png", dpi=150)
plt.show()
```
Плотная компоновка (чтобы подписи не обрезались), сохранение в `graph.png` с
разрешением 150 dpi и показ окна графика.

---

### 2.13. test/test_main.cpp — точка входа тестов

```cpp
#include <gtest/gtest.h>

#include <iostream>
```
Заголовок Google Test и `<iostream>` (для своих сообщений).

```cpp
#ifdef _WIN32
#include <windows.h>
#endif
```
На Windows подключаем `windows.h` — он нужен для функций консоли ниже
(`SetConsoleOutputCP`, `GetConsoleProcessList`). На других ОС блок пропускается.

```cpp
int main(int argc, char** argv)
{
```
Своя **точка входа тестов** — заменяет стандартную gtest-овскую, чтобы добавить
баннер и удержать окно.

```cpp
#ifdef _WIN32
    SetConsoleOutputCP(65001);
#endif
```
Ставим кодовую страницу консоли 65001 (UTF-8), чтобы русский текст в отчёте
тестов не превращался в «кракозябры».

```cpp
    ::testing::InitGoogleTest(&argc, argv);
```
Обязательный вызов инициализации gtest: разбирает параметры командной строки
(например, `--gtest_filter`).

```cpp
    std::cout << "============================================================\n"
              << " OTIS-2026 | Лабораторная работа №3\n"
              << " Вариант 6, Низамутдинов М.А.\n"
              << " Модульные тесты (Google Test)\n"
              << "============================================================\n";
```
Печатаем баннер до запуска тестов — красиво для скриншота в отчёт.

```cpp
    const int result = RUN_ALL_TESTS();
```
**Запуск всех тестов**. Возвращает 0, если всё прошло, иначе — ненулевой код.

```cpp
    std::cout << "\n============================================================\n";
    if (result == 0)
        std::cout << " РЕЗУЛЬТАТ: все тесты пройдены успешно.\n";
    else
        std::cout << " РЕЗУЛЬТАТ: есть проваленные тесты!\n";
    std::cout << "============================================================\n";
```
Печатаем итоговый вердикт в зависимости от кода возврата.

```cpp
#ifdef _WIN32

    DWORD attached[8];
    if (GetConsoleProcessList(attached, 8) == 1)
    {
        std::cout << "\nНажмите Enter, чтобы закрыть окно...";
        std::cin.ignore(1000, '\n');
        std::cin.get();
    }
#endif
```
**Удержание окна на Windows.** `GetConsoleProcessList` возвращает число
процессов, присоединённых к консоли. Если их 1 (окно открыто двойным кликом по
exe), ждём нажатия Enter — иначе окно мгновенно закроется и результат не
увидеть. Если тесты запускают из IDE/терминала (процессов больше) — не тормозим.

```cpp
    return result;
}
```
Возвращаем код результата тестов (важно для ctest: 0 — успех).

---

### 2.14. test/test_pid.cpp — 5 модульных тестов

```cpp
#include <gtest/gtest.h>

#include <cmath>
#include <string>

#include "Model1_6.h"
#include "Model2_8.h"
#include "Model3_10.h"
#include "PIDController.h"
#include "StabilityAnalyzer.h"
```
Заголовок gtest и все классы, которые тестируем. `<cmath>` — для `std::sin`,
`<string>` — для `std::to_string`.

**Тест 1. `PIDController.MathClampAndReset`**

```cpp
TEST(PIDController, MathClampAndReset)
{
    {
        SCOPED_TRACE("первый такт: пустая история ошибок, du = Kp*e + Ki*e*dt");
        PIDController pid(2.0, 0.5, 0.2, 1.0, -10.0, 10.0);

        EXPECT_DOUBLE_EQ(pid.step(1.0, 0.0), 2.7);
    }
```
`TEST(SuiteName, TestName)` — объявление теста. `SCOPED_TRACE` — при провале
покажет поясняющий текст. Проверяем **первый такт**: `e = 1 − 0 = 1`,
`Δu = 2·(1−0) + 0.5·1·1 + (0.2/1)·(1 − 0 + 0) = 2 + 0.5 + 0.2 = 2.7`,`u = 0 + 2.7 = 2.7`.
`EXPECT_DOUBLE_EQ` — сравнение чисел с плавающей точкой.

```cpp
    {
        SCOPED_TRACE("второй такт: учитывается история ошибок e(t-1), e(t-2)");
        PIDController pid(2.0, 0.5, 0.2, 1.0, -10.0, 10.0);
        pid.step(1.0, 0.0);
        EXPECT_NEAR(pid.step(1.0, 0.5), 2.7 - 1.05, 1e-12);
    }
```
**Второй такт** учитывает историю: `e1 = 1 − 0.5 = 0.5`, старые ошибки
`e_prev1 = 1, e_prev2 = 0`. `Δu = 2·(0.5−1) + 0.5·0.5 + 0.2·(0.5 − 2·1 + 0) =
−1 + 0.25 − 0.3 = −1.05`, `u = 2.7 − 1.05`. `EXPECT_NEAR` — сравнение с допуском
`1e-12` (страховка от накопления).

```cpp
    {
        SCOPED_TRACE("обрезка по пределам актуатора и удержание на границе");
        PIDController pid(100.0, 0.0, 0.0, 1.0, -5.0, 5.0);
        EXPECT_DOUBLE_EQ(pid.step(50.0, 0.0), 5.0);
        EXPECT_DOUBLE_EQ(pid.step(50.0, 0.0), 5.0);
    }
```
С огромным `Kp` управление «пробило бы» лимит — проверяем, что оно **обрезается**
до `uMax = 5` и остаётся на границе на следующем такте (anti-windup).

```cpp
    {
        SCOPED_TRACE("reset() полностью обнуляет память регулятора");
        PIDController pid(2.0, 0.5, 0.2, 1.0, -10.0, 10.0);
        pid.step(1.0, 0.0);
        pid.reset();
        EXPECT_DOUBLE_EQ(pid.step(1.0, 0.0), 2.7);
    }
}
```
После `step` и `reset()` следующий такт снова даёт `2.7` — как в самый первый раз.
Значит, `reset()` действительно обнулил память.

**Тест 2. `ClosedLoop.FollowsModel16ReferenceTrajectory`**

```cpp
TEST(ClosedLoop, FollowsModel16ReferenceTrajectory)
{

    PIDController pid(0.2, 0.1, 0.0, 1.0, -100.0, 100.0);
    Model1_6 plant(0.4, 0.3, 0.1, 1.0);

    const double expectedU[] = {3.0, 3.1, 3.41, 3.461};
    const double expectedY[] = {3.0, 4.3, 6.03, 7.463};
```
Контур «ПИД + модель 1.6». `expectedU/expectedY` — **эталонная траектория**,
посчитанная вручную (совпадает с приложением 16.3 отчёта). Если код и математика
согласуются — эти массивы совпадут с расчётом.

```cpp
    double y = 0.0, yPrev = 0.0, yPrev2 = 0.0;
    for (int t = 0; t < 4; ++t)
    {
        SCOPED_TRACE("такт " + std::to_string(t));
        const double u = pid.step(10.0, y);
        EXPECT_NEAR(u, expectedU[t], 1e-9);
        const double nextY = plant.calculateNext(y, yPrev, yPrev2, u, 1.0);
        yPrev2 = yPrev;
        yPrev = y;
        y = nextY;
        EXPECT_NEAR(y, expectedY[t], 1e-9);
    }
}
```
Прогоняем 4 такта, на каждом сверяем `u` и `y` с эталоном. `SCOPED_TRACE`
подскажет номер такта при сбое. Такт = `std::to_string(t)` (число в строку).

**Тест 3. `ClosedLoop.ReachesSetpointWithinEps`**

```cpp
TEST(ClosedLoop, ReachesSetpointWithinEps)
{

    PIDController pid(0.3, 0.1, 0.0, 1.0, -100.0, 100.0);
    Model1_6 plant(0.4, 0.3, 0.1, 1.0);

    const double w = 10.0;
    double y = 0.0, yPrev = 0.0, yPrev2 = 0.0;
    for (int t = 0; t < 200; ++t)
    {
        const double u = pid.step(w, y);
        const double nextY = plant.calculateNext(y, yPrev, yPrev2, u, 1.0);
        yPrev2 = yPrev;
        yPrev = y;
        y = nextY;
    }
    EXPECT_NEAR(w - y, 0.0, 0.05);
}
```
Прогоняем 200 тактов **ПИ-**регулятором (`Kd = 0`) и проверяем, что выход
**дошёл до уставки**: `|w − y| ≤ 0.05`. Это тест сходимости/статики (I-часть
уничтожает статическую ошибку).

**Тест 4. `Plants.ReturnKnownValues`**

```cpp
TEST(Plants, ReturnKnownValues)
{
    {
        SCOPED_TRACE("Model 1.6: y(t+1) = a1*y + a2*yPrev + a3*yPrev2 + b*u");
        Model1_6 m(0.5, 0.3, 0.2, 2.0);

        EXPECT_DOUBLE_EQ(m.calculateNext(1.0, 2.0, 3.0, 1.0, 1.0), 3.7);
        EXPECT_STREQ(m.getName(), "Model 1.6 - Third-Order Dynamic System");
    }
```
Проверяем формулу 1.6 на конкретных числах:
`0.5·1 + 0.3·2 + 0.2·3 + 2·1 = 3.7`. `EXPECT_STREQ` — сравнение C-строк
(имя модели — точь-в-точь).

```cpp
    {
        SCOPED_TRACE("Model 2.8: логистическая карта + sin-возмущение");
        Model2_8 m(1.0, 2.0, 3.0);

        EXPECT_NEAR(m.calculateNext(0.5, 1.0, 0.0, 1.0, 1.0),
                    2.25 + 3.0 * std::sin(1.0), 1e-12);
    }
```
Модель 2.8: `1·0.5·(1−0.5) + 2·1 + 3·sin(1·1) = 0.25 + 2 + 3·sin(1) = 2.25 + 3·sin(1)`.
Сравниваем с допуском (в правой части — «теоретическое» значение).

```cpp
    {
        SCOPED_TRACE("Model 3.10: шаг Эйлера для dy/dt = -a*y + b + u");
        Model3_10 m(2.0, 1.0);

        EXPECT_DOUBLE_EQ(m.calculateNext(1.0, 0.0, 0.0, 3.0, 0.5), 2.0);
    }
}
```
Модель 3.10: `y + dt·(−a·y + b + u) = 1 + 0.5·(−2·1 + 1 + 3) = 1 + 0.5·2 = 2.0`.

**Тест 5. `Stability.LinearModelVerdictsAndReport`**

```cpp
TEST(Stability, LinearModelVerdictsAndReport)
{
    {
        SCOPED_TRACE("устойчивый набор коэффициентов");
        const StabilityReport report = StabilityAnalyzer::analyzeModel1_6(0.4, 0.3, 0.1);
        EXPECT_EQ(report.verdict, StabilityVerdict::Stable);
        EXPECT_LT(report.spectralRadius, 1.0);
        EXPECT_FALSE(StabilityAnalyzer::needsWarning(report));
        EXPECT_TRUE(StabilityAnalyzer::describe(report).find("STABLE") != std::string::npos);
    }
```
**Устойчивый набор** `0.4, 0.3, 0.1`: вердикт `Stable`, спектральный радиус `< 1`,
предупреждение не нужно, а в описании есть слово `STABLE`. `EXPECT_EQ` — равенство,
`EXPECT_LT` — «меньше», `EXPECT_FALSE/TRUE` — булевы проверки, `.find(...) != npos`
— «подстрока найдена».

```cpp
    {
        SCOPED_TRACE("неустойчивый набор: корень z = 2");
        const StabilityReport report = StabilityAnalyzer::analyzeModel1_6(2.0, 0.0, 0.0);
        EXPECT_EQ(report.verdict, StabilityVerdict::Unstable);
        EXPECT_GT(report.spectralRadius, 1.0);
        EXPECT_TRUE(StabilityAnalyzer::needsWarning(report));
        EXPECT_FALSE(StabilityAnalyzer::warningText(report).empty());
    }
```
**Неустойчивый набор** `2, 0, 0`: характеристическое уравнение `z³ − 2z² = 0`
даёт корень `z = 2` (вне круга). Вердикт `Unstable`, радиус `> 1`, предупреждение
нужно и текст предупреждения непустой.

```cpp
    {
        SCOPED_TRACE("стабильность тривиальных полиномов");
        EXPECT_TRUE(StabilityAnalyzer::isStable({1.0}));
        EXPECT_TRUE(StabilityAnalyzer::isStable({1.0, 2.0, 0.0}));
    }
}
```
**Вырожденные случаи**: константа `{1}` и многочлен с нулевым старшим
коэффициентом `{1, 2, 0}` (после снятия нуля — константа) должны считаться
устойчивыми. Это проверка устойчивости к «краевым» входам.

---

### 2.15. CMakeLists.txt (корень)

```cmake
cmake_minimum_required(VERSION 3.20)
project(OTIS_Task_03_Variant_6 LANGUAGES CXX)
add_subdirectory(src)
```
- минимальная версия CMake — 3.20 (нужна для некоторых команд ниже);
- имя проекта, язык C++;
- `add_subdirectory(src)` — вся сборка описана в `src/CMakeLists.txt`;
  корневой файл лишь «входит» туда.

---

### 2.16. src/CMakeLists.txt — сборочный скрипт

```cmake
cmake_minimum_required(VERSION 3.20)

project(OTIS_Task_03_Variant_6 LANGUAGES CXX)
```
Повтор минимальной версии и имени проекта.

```cmake
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
```
Стандарт C++17; `REQUIRED ON` — без него компилировать нельзя;
`EXTENSIONS OFF` — запрет компилятор-специфичных расширений (переносимость).

```cmake
if(NOT CMAKE_CONFIGURATION_TYPES AND NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()
```
Если тип сборки не задан (для одно-конфигурационных генераторов, вроде
Makefile), по умолчанию ставим `Debug`.

```cmake
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
foreach(config ${CMAKE_CONFIGURATION_TYPES})
    string(TOUPPER "${config}" config_upper)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY_${config_upper} "${CMAKE_BINARY_DIR}/bin/${config}")
endforeach()
```
Кладём исполняемые файлы в `bin/` (а для многоконфигурационных — в `bin/Debug`,
`bin/Release`, ...). Это делает предсказуемыми пути для bat-скриптов.

```cmake
option(OTIS_ENABLE_COVERAGE "Включить инструментацию покрытия (gcov/LLVM)" OFF)
```
Опция сборки: включать ли покрытие кода (по умолчанию выключено).

```cmake
include(FetchContent)

set(GTEST_VERSION "1.14.0" CACHE STRING "Версия Google Test")
set(OTIS_GTEST_SOURCE_DIR "" CACHE PATH
    "Готовый каталог с исходниками googletest (задается, если нет сети)")

set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
set(BUILD_GMOCK ON CACHE BOOL "" FORCE)
```
Подключаем `FetchContent` (скачивание зависимостей на этапе конфигурации).
Задаём версию gtest 1.14.0; возможность указать локальный каталог с исходниками
(если нет интернета — `OTIS_GTEST_SOURCE_DIR`). Три `FORCE`-настройки: общий
CRT с основным кодом (важно на MSVC), не устанавливать gtest в систему,
собрать gmock (нужен gtest'у).

```cmake
if(OTIS_GTEST_SOURCE_DIR)
    message(STATUS "Google Test: используется локальный каталог ${OTIS_GTEST_SOURCE_DIR}")
    FetchContent_Declare(googletest
        SOURCE_DIR "${OTIS_GTEST_SOURCE_DIR}"
    )
else()
    FetchContent_Declare(googletest
        URL https://github.com/google/googletest/archive/refs/tags/v${GTEST_VERSION}.tar.gz
        DOWNLOAD_EXTRACT_TIMESTAMP TRUE
    )
endif()

FetchContent_MakeAvailable(googletest)
```
Если задан локальный каталог — берём gtest оттуда, иначе скачиваем архив
релиза с GitHub. `FetchContent_MakeAvailable` — скачать (если нужно) и
подключить цели gtest к проекту.

```cmake
add_library(otis_core STATIC
    Model1_6.cpp
    Model2_8.cpp
    Model3_10.cpp
    StabilityAnalyzer.cpp
)
```
Статическая **библиотека** `otis_core` из «чистой» логики (без `main`) — её
используют и программа, и тесты. Это исключает дублирование и упрощает тесты.

```cmake
target_include_directories(otis_core PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_compile_features(otis_core PUBLIC cxx_std_17)
```
Делаем каталог `src` доступным для `#include "..."` у всех, кто линкует
`otis_core` (`PUBLIC` — распространяется на потребителей). Включаем C++17.

```cmake
if(MSVC)
    target_compile_options(otis_core PRIVATE /W4 /permissive- /utf-8)
else()
    target_compile_options(otis_core PRIVATE -Wall -Wextra -Wpedantic)
endif()
```
Предупреждения компилятора по максимуму: на MSVC — `/W4 /permissive- /utf-8`
(строгие предупреждения, соответствие стандарту, UTF-8 исходники); на gcc/clang —
`-Wall -Wextra -Wpedantic`.

```cmake
if(OTIS_ENABLE_COVERAGE)
    if(MSVC)
        message(WARNING "Покрытие через gcovr требует GCC/Clang; для MSVC используйте "
                        "OpenCppCoverage или VS Enterprise.")
    else()
        target_compile_options(otis_core PRIVATE --coverage -O0 -g)
        target_link_options(otis_core INTERFACE --coverage)
    endif()
endif()
```
Если включено покрытие: на MSVC — предупреждение (gcov там не работает), на
gcc/clang — флаги `--coverage -O0 -g` (инструментация и отладочная информация).

```cmake
add_executable(otis_task_03 main.cpp)
target_link_libraries(otis_task_03 PRIVATE otis_core)
```
Основная программа `otis_task_03` из `main.cpp`, линкуется с логикой `otis_core`.

```cmake
add_custom_command(TARGET otis_task_03 POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/plot.py"
        "$<TARGET_FILE_DIR:otis_task_03>/plot.py"
)
```
**Пост-шаг сборки**: копируем `plot.py` рядом с готовым exe, чтобы его можно было
запустить прямо оттуда и он нашёл `pid_result.csv` (лежащий там же).

```cmake
enable_testing()
```
Включаем поддержку тестов (нужно для `ctest`).

```cmake
add_executable(otis_tests
    ../test/test_main.cpp
    ../test/test_pid.cpp
)

target_link_libraries(otis_tests PRIVATE otis_core GTest::gtest)
```
Тестовое приложение из двух файлов, линкуется с `otis_core` и библиотекой gtest.

```cmake
if(MSVC)
    target_compile_options(otis_tests PRIVATE /W4 /permissive- /utf-8)
else()
    target_compile_options(otis_tests PRIVATE -Wall -Wextra -Wpedantic)
endif()
```
Те же строгие предупреждения для тестов.

```cmake
include(GoogleTest)
gtest_discover_tests(otis_tests
    DISCOVERY_TIMEOUT 60
    PROPERTIES LABELS "unit"
)
```
Модуль CMake `GoogleTest`; `gtest_discover_tests` **автоматически регистрирует**
каждый TEST как отдельный тест ctest (запускает exe со списком тестов и читает
их). `DISCOVERY_TIMEOUT 60` — тайм-аут на обнаружение, `LABELS "unit"` — метка.

```cmake
add_custom_target(run_tests
    COMMAND ${CMAKE_CTEST_COMMAND} --test-dir "${CMAKE_BINARY_DIR}"
            --build-config $<CONFIG> --output-on-failure
    DEPENDS otis_tests
    WORKING_DIRECTORY "${CMAKE_BINARY_DIR}"
    USES_TERMINAL
    COMMENT "Сборка и запуск Google Test через ctest"
)
```
Пользовательская цель `run_tests` — удобная команда «собрать и прогнать тесты»
через ctest. `--output-on-failure` печатает вывод только упавших тестов,
`DEPENDS otis_tests` — сначала собрать тестовый exe.

---

### 2.17. Doxyfile — конфиг Doxygen

```ini
PROJECT_NAME      = "OTIS-2026 task_03 - PID controller"
PROJECT_BRIEF     = "PID regulation of plant models 1.6 / 2.8 / 3.10 (variant 6)"

OUTPUT_DIRECTORY  = doc
HTML_OUTPUT       = html

INPUT             = src
FILE_PATTERNS     = *.h *.cpp
RECURSIVE         = YES

GENERATE_HTML     = YES
GENERATE_LATEX    = NO
EXTRACT_ALL       = YES
QUIET             = YES
```
- имя и краткое описание проекта (появятся на титуле HTML);
- результат в `doc/html`;
- анализировать каталог `src` (только `.h`/`.cpp`, рекурсивно);
- генерировать HTML, но не LaTeX (LaTeX не нужен для GitHub Pages);
- `EXTRACT_ALL = YES` — документировать всё, даже без явных `@brief`;
- `QUIET = YES` — меньше «шума» в консоли при генерации.

---

### 2.18. run_all.bat — полный цикл (сборка → тесты → документация)

```bat
@echo off
chcp 65001 >nul
setlocal EnableExtensions
title task_03 - build, tests, doxygen docs
```
Выключаем эхо команд, ставим UTF-8 (`chcp 65001`), включаем расширения,
задаём заголовок окна.

```bat
set "ROOT=%~dp0"
set "BUILD=%ROOT%build"
set "CONFIG=Release"
if not "%~1"=="" set "CONFIG=%~1"
```
`ROOT` — каталог самого скрипта (`%~dp0`), `BUILD` — папка сборки, `CONFIG` —
конфигурация (`Release`), можно переопределить первым аргументом.

```bat
where cmake >nul 2>nul
if errorlevel 1 (
    echo.
    echo  *** CMake не найден в PATH! ***
    echo  Установите: winget install -e --id Kitware.CMake
    echo.
    pause
    exit /b 1
)
```
Проверяем наличие `cmake` в PATH; если нет — понятное сообщение и выход с кодом 1.

```bat
echo =======================================
echo  [STEP 1/3] Compiling and Testing...
echo =======================================
cmake -S "%ROOT%src" -B "%BUILD%"
if errorlevel 1 goto error

cmake --build "%BUILD%" --config %CONFIG%
if errorlevel 1 goto error
```
Шаг 1: конфигурация (`-S` исходники, `-B` сборка) и сборка. Любая ошибка — `goto error`.

```bat
ctest --test-dir "%BUILD%" -C %CONFIG% --output-on-failure > "%ROOT%test_report.txt" 2>&1
set "TEST_RESULT=%errorlevel%"
type "%ROOT%test_report.txt"
if not "%TEST_RESULT%"=="0" goto tests_failed
```
Запускаем `ctest`, вывод (stdout+stderr) пишем в `test_report.txt`, печатаем его
на экран, запоминаем код возврата. Если тесты упали — отдельная ветка.

```bat
echo.
echo =======================================
echo  [STEP 2/3] Generating Doxygen Docs...
echo =======================================
set "DOXYGEN="
where doxygen >nul 2>nul
if not errorlevel 1 set "DOXYGEN=doxygen"
if not defined DOXYGEN if exist "%ProgramFiles%\doxygen\bin\doxygen.exe" set "DOXYGEN=%ProgramFiles%\doxygen\bin\doxygen.exe"
if not defined DOXYGEN (
    echo  doxygen не найден - генерация документации пропущена.
    echo  Установите: winget install -e --id DimitriVanHeesch.Doxygen
    goto docs_done
)
```
Шаг 2: ищем `doxygen` сначала в PATH, потом в стандартном каталоге установки.
Если не нашли — сообщение и `goto docs_done` (пропускаем, не считаем ошибкой).

```bat
pushd "%ROOT%"
"%DOXYGEN%" "%ROOT%Doxyfile"
set "DOXL=%errorlevel%"
popd
if not "%DOXL%"=="0" goto error
echo  Документация готова: doc\html\index.html
:docs_done
```
Заходим в корень (`pushd`/`popd` — временная смена каталога), генерируем
документацию, проверяем код возврата, печатаем путь к результату.

```bat
echo.
echo =======================================
echo  [STEP 3/3] Execution Finished Successfully!
echo =======================================
echo  Тесты: отчёт в test_report.txt
echo  Документация: doc\html\index.html
pause
endlocal
exit /b 0
```
Шаг 3: итог, напоминание, где лежат отчёт тестов и документация. `pause` —
чтобы окно не закрылось (нужно для скриншота). `exit /b 0` — успех.

```bat
:tests_failed
echo.
echo =======================================
echo  РЕЗУЛЬТАТ: ЕСТЬ ПРОВАЛЕННЫЕ ТЕСТЫ (см. test_report.txt).
echo =======================================
pause
endlocal & exit /b %TEST_RESULT%
```
Ветка «тесты провалены»: сообщение, `pause`, выход с кодом тестов
(`endlocal & exit /b` — снять локализацию и вернуть код).

```bat
:error
echo.
echo *** FAILED! Смотрите вывод выше. ***
pause
endlocal
exit /b 1
```
Общая ветка ошибки сборки/конфигурации.

---

### 2.19. run_program.bat — интерактивный запуск

```bat
@echo off
chcp 65001 >nul
setlocal EnableExtensions
title task_03 - PID simulation (interactive)
```
Как и раньше: UTF-8, заголовок.

```bat
set "ROOT=%~dp0"
set "BUILD=%ROOT%build"
set "CONFIG=Release"
set "EXE=%BUILD%\bin\%CONFIG%\otis_task_03.exe"

if exist "%EXE%" goto run_program
```
Задаём пути. Если exe уже собран — сразу к запуску, иначе собираем ниже.

```bat
echo  Исполняемый файл не найден - выполняется сборка...
where cmake >nul 2>nul
if errorlevel 1 (
    echo  *** CMake не найден в PATH! ***
    echo  Установите: winget install -e --id Kitware.CMake
    goto error
)

cmake -S "%ROOT%." -B "%BUILD%"
if errorlevel 1 goto error
cmake --build "%BUILD%" --config %CONFIG%
if errorlevel 1 goto error
```
Конфигурируем и собираем проект (как в `run_all.bat`).

```bat
if not exist "%EXE%" (
    echo  *** otis_task_03.exe не найден после сборки! ***
    goto error
)

:run_program
echo.
echo  Ответьте на вопросы программы: объект, параметры ПИД, задание w, режим.
echo.
pushd "%BUILD%\bin\%CONFIG%"
"%EXE%"
```
Проверяем, что exe появился; печатаем подсказку. `pushd` в каталог с exe (там же
`plot.py` из пост-шага сборки и создастся `pid_result.csv`), запускаем программу.

```bat
if exist pid_result.csv (
    where python >nul 2>nul
    if not errorlevel 1 python plot.py
)
popd
```
Если программа записала CSV и в системе есть `python` — строим график `graph.png`
через `plot.py`. Затем `popd` — возврат в исходный каталог.

```bat
echo.
pause
endlocal
exit /b 0

:error
echo.
echo *** FAILED! Смотрите вывод выше. ***
pause
endlocal
exit /b 1
```
Пауза (для скриншота), выход 0; ветка ошибки — выход 1.

---

## ЧАСТЬ 3. КАК ЭТО РАБОТАЕТ ВМЕСТЕ (короткая сводка)

1. `main()` спрашивает объект → `createPlant` создаёт нужную модель
   (`Model1_6` / `Model2_8` / `Model3_10`) как `unique_ptr<Model>`.
   Для линейной модели сначала печатается отчёт устойчивости (`StabilityAnalyzer`).
2. `createPid` спрашивает `Kp, Ki, Kd, dt, uMin, uMax` и создаёт `PIDController`.
3. `selectMode` выбирает режим (n тактов / до `|e|<eps`).
4. `simulate` крутит замкнутый контур: `e = w − y` → `u = pid.step(...)` →
   `y = plant.calculateNext(...)`, печатает таблицу и пишет CSV, плюс считает
   выход открытого контура для сравнения.
5. `plot.py` читает CSV и рисует график.
6. `test/` независимо проверяет всю математику (ПИД, модели, устойчивость).

---

## ЧАСТЬ 4. ЧТО СПРОСЯТ НА ЗАЩИТЕ (быстрые подсказки)

- **Почему деструктор `virtual`?** Полиморфное удаление через `Model*`; иначе
  не вызовется деструктор наследника.
- **Зачем рекуррентная форма ПИД?** Не накапливает большую сумму напрямую,
  считает приращение `Δu` — устойчивее и совпадает с методичкой («алгоритм скорости»).
- **Что даёт обрезка `[uMin, uMax]`?** Учёт физики актуатора + простейший anti-windup.
- **Как проверяется устойчивость?** Критерий Шура (без явного поиска корней) +
  численный поиск корней (Дюран–Кернер) для отчёта; устойчиво, если `|z|max < 1`.
- **Почему два способа (Шур и корни)?** Шур — быстрый надёжный вердикт,
  корни — наглядное объяснение студенту/преподавателю.
- **Как тесты гарантируют правильность?** Эталонная траектория (4 такта),
  контрольные точки статики (`u* = w/g`) и краевые случаи.

Готово: структура объяснена, код разобран построчно.
