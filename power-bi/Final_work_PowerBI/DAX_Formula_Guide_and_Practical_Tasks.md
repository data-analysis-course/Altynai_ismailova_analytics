# DAX Formula Guide and Practical Tasks

Справочник сопровождает 30 индивидуальных Power BI-проектов. Создайте меры самостоятельно: указаны цель, поля, функции и ожидаемый результат.

## Basic DAX

### SUM

**Синтаксис:** `SUM(<column>)`

**Назначение:** Суммирует числовой столбец.

**Пример:**

```dax
Total Revenue = SUM(Sales[revenue])
```

**Типичная ошибка:** Использование текстового столбца.

### AVERAGE

**Синтаксис:** `AVERAGE(<column>)`

**Назначение:** Среднее значение.

**Пример:**

```dax
Avg Price = AVERAGE(Products[price])
```

**Типичная ошибка:** Игнорирование пустых значений.

### COUNT

**Синтаксис:** `COUNT(<column>)`

**Назначение:** Подсчёт непустых значений.

**Пример:**

```dax
Count Scores = COUNT(Grades[score])
```

**Типичная ошибка:** Путаница с COUNTROWS.

### COUNTROWS

**Синтаксис:** `COUNTROWS(<table>)`

**Назначение:** Количество строк.

**Пример:**

```dax
Orders Count = COUNTROWS(Orders)
```

**Типичная ошибка:** Использование вместо DISTINCTCOUNT.

### DISTINCTCOUNT

**Синтаксис:** `DISTINCTCOUNT(<column>)`

**Назначение:** Уникальные значения.

**Пример:**

```dax
Unique Customers = DISTINCTCOUNT(Orders[customer_id])
```

**Типичная ошибка:** Подсчёт строк вместо уникальных значений.

### MIN

**Синтаксис:** `MIN(<column>)`

**Назначение:** Минимум.

**Пример:**

```dax
Min Price = MIN(Products[price])
```

**Типичная ошибка:** Применение к тексту.

### MAX

**Синтаксис:** `MAX(<column>)`

**Назначение:** Максимум.

**Пример:**

```dax
Max Price = MAX(Products[price])
```

**Типичная ошибка:** Применение к тексту.

## Mathematical DAX

### SUMX

**Синтаксис:** `SUMX(<table>, <expression>)`

**Назначение:** Построчный расчёт и сумма.

**Пример:**

```dax
Line Revenue = SUMX(Sales, Sales[quantity] * Sales[price])
```

**Типичная ошибка:** SUM вместо SUMX.

### AVERAGEX

**Синтаксис:** `AVERAGEX(<table>, <expression>)`

**Назначение:** Построчный расчёт и среднее.

**Пример:**

```dax
Avg Line Value = AVERAGEX(Sales, Sales[quantity] * Sales[price])
```

**Типичная ошибка:** Неверная таблица.

### DIVIDE

**Синтаксис:** `DIVIDE(<numerator>, <denominator>[, <alternate>])`

**Назначение:** Безопасное деление.

**Пример:**

```dax
Margin % = DIVIDE([Profit], [Revenue], 0)
```

**Типичная ошибка:** Деление без защиты от нуля.

## Logical DAX

### IF

**Синтаксис:** `IF(<condition>, <true>, <false>)`

**Назначение:** Условие.

**Пример:**

```dax
High Value = IF([Revenue] > 1000, "High", "Low")
```

**Типичная ошибка:** Текст без кавычек.

### SWITCH

**Синтаксис:** `SWITCH(<expression>, <value>, <result>[, ...][, <else>])`

**Назначение:** Множественный выбор.

**Пример:**

```dax
Priority = SWITCH([Score], 1, "Low", 2, "Medium", 3, "High", "Unknown")
```

**Типичная ошибка:** Забытый else.

## Filter Context

### CALCULATE

**Синтаксис:** `CALCULATE(<expression>[, <filter>...])`

**Назначение:** Изменение контекста фильтрации.

**Пример:**

```dax
Revenue 2025 = CALCULATE([Total Revenue], Calendar[year] = 2025)
```

**Типичная ошибка:** Нет связи Calendar.

### FILTER

**Синтаксис:** `FILTER(<table>, <condition>)`

**Назначение:** Фильтрация строк.

**Пример:**

```dax
High Value Sales = CALCULATE([Total Revenue], FILTER(Sales, Sales[revenue] > 1000))
```

**Типичная ошибка:** FILTER без CALCULATE.

### ALL

**Синтаксис:** `ALL(<table>|<column>)`

**Назначение:** Удаление фильтров.

**Пример:**

```dax
Revenue All Regions = CALCULATE([Total Revenue], ALL(Customers[region]))
```

**Типичная ошибка:** Непонимание фильтров.

### REMOVEFILTERS

**Синтаксис:** `REMOVEFILTERS(<table>|<column>)`

**Назначение:** Удаление фильтров.

**Пример:**

```dax
Revenue All Products = CALCULATE([Total Revenue], REMOVEFILTERS(Products))
```

**Типичная ошибка:** Смешивание с ALL.

## Relationship Functions

### RELATED

**Синтаксис:** `RELATED(<column>)`

**Назначение:** значение из связанной таблицы.

**Пример:**

```dax
Customer Region = RELATED(Customers[region])
```

**Типичная ошибка:** RELATED в dimension table.

## Time Intelligence

### TOTALYTD

**Синтаксис:** `TOTALYTD(<expression>, <dates>[, <filter>])`

**Назначение:** Накопленный итог с начала года.

**Пример:**

```dax
Revenue YTD = TOTALYTD([Total Revenue], Calendar[date])
```

**Типичная ошибка:** Нет Calendar.

### DATEADD

**Синтаксис:** `DATEADD(<dates>, <number>, <interval>)`

**Назначение:** Сдвиг дат.

**Пример:**

```dax
Revenue Prev Month = CALCULATE([Total Revenue], DATEADD(Calendar[date], -1, MONTH))
```

**Типичная ошибка:** Неверный интервал.

### SAMEPERIODLASTYEAR

**Синтаксис:** `SAMEPERIODLASTYEAR(<dates>)`

**Назначение:** Аналогичный период прошлого года.

**Пример:**

```dax
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Calendar[date]))
```

**Типичная ошибка:** Нет Calendar.

## Calculated Columns vs Measures

| Критерий | Calculated Column | Measure |
|---|---|---|
| Когда рассчитывается | При загрузке модели | При использовании в визуализации |
| Хранится ли | Да, построчно | Нет |
| Зависит от фильтров | Нет | Да |
| Когда использовать | Флаги, категории | KPI, агрегаты, временные показатели |

## Индивидуальные меры по вариантам


### Вариант 01. E-commerce Sales Analytics

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | Order_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `Order_Items Count` | Basic | Количество строк | Order_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | Order_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | Order_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | Order_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | Order_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, Order_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | Order_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | Order_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | Order_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | Order_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 02. Retail Chain Performance

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | Sales_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `Sales_Items Count` | Basic | Количество строк | Sales_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | Sales_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | Sales_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | Sales_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | Sales_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, Sales_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | Sales_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | Sales_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | Sales_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | Sales_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 03. Supermarket Operations

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | Sales_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `Sales_Items Count` | Basic | Количество строк | Sales_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | Sales_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | Sales_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | Sales_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | Sales_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, Sales_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | Sales_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | Sales_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | Sales_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | Sales_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 04. Pharmacy Sales & Inventory

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Sale Id` | Basic | Общая сумма | Sales[sale_id] | SUM | Создайте меру. | Общая сумма |
| 2 | `Sales Count` | Basic | Количество строк | Sales | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Sale Id` | Basic | Уникальные значения | Sales[sale_id] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Sale Id` | Basic | Среднее | Sales[sale_id] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Sale Id` | Basic | Минимум | Sales[sale_id] | MIN | Создайте меру. | Минимум |
| 6 | `Max Sale Id` | Basic | Максимум | Sales[sale_id] | MAX | Создайте меру. | Максимум |
| 7 | `Sale Id per Record` | Intermediate | Значение на запись | Total Sale Id, Sales Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Sale Id Iterated` | Intermediate | Построчный расчёт | Sales[sale_id] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Sale Id Flag` | Intermediate | Флаг по условию | Sales[sale_id] | IF | Создайте меру. | High / Low |
| 10 | `Sale Id Category` | Intermediate | Категоризация | Sales[sale_id] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Sale Id YTD` | Advanced | Накопленный итог | Sales[sale_id], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Sale Id LY` | Advanced | Прошлый год | Total Sale Id, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 05. Restaurant Operations

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | Order_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `Order_Items Count` | Basic | Количество строк | Order_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | Order_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | Order_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | Order_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | Order_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, Order_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | Order_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | Order_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | Order_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | Order_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 06. Coffee Chain Loyalty

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | Order_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `Order_Items Count` | Basic | Количество строк | Order_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | Order_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | Order_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | Order_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | Order_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, Order_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | Order_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | Order_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | Order_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | Order_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 07. Food Delivery Performance

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Actual Minutes` | Basic | Общая сумма | Deliveries[actual_minutes] | SUM | Создайте меру. | Общая сумма |
| 2 | `Deliveries Count` | Basic | Количество строк | Deliveries | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Actual Minutes` | Basic | Уникальные значения | Deliveries[actual_minutes] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Actual Minutes` | Basic | Среднее | Deliveries[actual_minutes] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Actual Minutes` | Basic | Минимум | Deliveries[actual_minutes] | MIN | Создайте меру. | Минимум |
| 6 | `Max Actual Minutes` | Basic | Максимум | Deliveries[actual_minutes] | MAX | Создайте меру. | Максимум |
| 7 | `Actual Minutes per Record` | Intermediate | Значение на запись | Total Actual Minutes, Deliveries Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Actual Minutes Iterated` | Intermediate | Построчный расчёт | Deliveries[actual_minutes] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Actual Minutes Flag` | Intermediate | Флаг по условию | Deliveries[actual_minutes] | IF | Создайте меру. | High / Low |
| 10 | `Actual Minutes Category` | Intermediate | Категоризация | Deliveries[actual_minutes] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Actual Minutes YTD` | Advanced | Накопленный итог | Deliveries[actual_minutes], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Actual Minutes LY` | Advanced | Прошлый год | Total Actual Minutes, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 08. Online Course Analytics

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Completion Percent` | Basic | Общая сумма | Progress[completion_percent] | SUM | Создайте меру. | Общая сумма |
| 2 | `Progress Count` | Basic | Количество строк | Progress | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Completion Percent` | Basic | Уникальные значения | Progress[completion_percent] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Completion Percent` | Basic | Среднее | Progress[completion_percent] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Completion Percent` | Basic | Минимум | Progress[completion_percent] | MIN | Создайте меру. | Минимум |
| 6 | `Max Completion Percent` | Basic | Максимум | Progress[completion_percent] | MAX | Создайте меру. | Максимум |
| 7 | `Completion Percent per Record` | Intermediate | Значение на запись | Total Completion Percent, Progress Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Completion Percent Iterated` | Intermediate | Построчный расчёт | Progress[completion_percent] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Completion Percent Flag` | Intermediate | Флаг по условию | Progress[completion_percent] | IF | Создайте меру. | High / Low |
| 10 | `Completion Percent Category` | Intermediate | Категоризация | Progress[completion_percent] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Completion Percent YTD` | Advanced | Накопленный итог | Progress[completion_percent], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Completion Percent LY` | Advanced | Прошлый год | Total Completion Percent, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 09. Fitness Club Membership

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Duration Minutes` | Basic | Общая сумма | Visits[duration_minutes] | SUM | Создайте меру. | Общая сумма |
| 2 | `Visits Count` | Basic | Количество строк | Visits | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Duration Minutes` | Basic | Уникальные значения | Visits[duration_minutes] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Duration Minutes` | Basic | Среднее | Visits[duration_minutes] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Duration Minutes` | Basic | Минимум | Visits[duration_minutes] | MIN | Создайте меру. | Минимум |
| 6 | `Max Duration Minutes` | Basic | Максимум | Visits[duration_minutes] | MAX | Создайте меру. | Максимум |
| 7 | `Duration Minutes per Record` | Intermediate | Значение на запись | Total Duration Minutes, Visits Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Duration Minutes Iterated` | Intermediate | Построчный расчёт | Visits[duration_minutes] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Duration Minutes Flag` | Intermediate | Флаг по условию | Visits[duration_minutes] | IF | Создайте меру. | High / Low |
| 10 | `Duration Minutes Category` | Intermediate | Категоризация | Visits[duration_minutes] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Duration Minutes YTD` | Advanced | Накопленный итог | Visits[duration_minutes], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Duration Minutes LY` | Advanced | Прошлый год | Total Duration Minutes, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 10. Cinema Attendance

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Price` | Basic | Общая сумма | Tickets[price] | SUM | Создайте меру. | Общая сумма |
| 2 | `Tickets Count` | Basic | Количество строк | Tickets | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Price` | Basic | Уникальные значения | Tickets[price] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Price` | Basic | Среднее | Tickets[price] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Price` | Basic | Минимум | Tickets[price] | MIN | Создайте меру. | Минимум |
| 6 | `Max Price` | Basic | Максимум | Tickets[price] | MAX | Создайте меру. | Максимум |
| 7 | `Price per Record` | Intermediate | Значение на запись | Total Price, Tickets Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Price Iterated` | Intermediate | Построчный расчёт | Tickets[price] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Price Flag` | Intermediate | Флаг по условию | Tickets[price] | IF | Создайте меру. | High / Low |
| 10 | `Price Category` | Intermediate | Категоризация | Tickets[price] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Price YTD` | Advanced | Накопленный итог | Tickets[price], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Price LY` | Advanced | Прошлый год | Total Price, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 11. HR Workforce Analytics

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Hours Worked` | Basic | Общая сумма | Attendance[hours_worked] | SUM | Создайте меру. | Общая сумма |
| 2 | `Attendance Count` | Basic | Количество строк | Attendance | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Hours Worked` | Basic | Уникальные значения | Attendance[hours_worked] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Hours Worked` | Basic | Среднее | Attendance[hours_worked] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Hours Worked` | Basic | Минимум | Attendance[hours_worked] | MIN | Создайте меру. | Минимум |
| 6 | `Max Hours Worked` | Basic | Максимум | Attendance[hours_worked] | MAX | Создайте меру. | Максимум |
| 7 | `Hours Worked per Record` | Intermediate | Значение на запись | Total Hours Worked, Attendance Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Hours Worked Iterated` | Intermediate | Построчный расчёт | Attendance[hours_worked] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Hours Worked Flag` | Intermediate | Флаг по условию | Attendance[hours_worked] | IF | Создайте меру. | High / Low |
| 10 | `Hours Worked Category` | Intermediate | Категоризация | Attendance[hours_worked] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Hours Worked YTD` | Advanced | Накопленный итог | Attendance[hours_worked], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Hours Worked LY` | Advanced | Прошлый год | Total Hours Worked, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 12. Recruiting Funnel

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Application Id` | Basic | Общая сумма | Applications[application_id] | SUM | Создайте меру. | Общая сумма |
| 2 | `Applications Count` | Basic | Количество строк | Applications | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Application Id` | Basic | Уникальные значения | Applications[application_id] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Application Id` | Basic | Среднее | Applications[application_id] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Application Id` | Basic | Минимум | Applications[application_id] | MIN | Создайте меру. | Минимум |
| 6 | `Max Application Id` | Basic | Максимум | Applications[application_id] | MAX | Создайте меру. | Максимум |
| 7 | `Application Id per Record` | Intermediate | Значение на запись | Total Application Id, Applications Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Application Id Iterated` | Intermediate | Построчный расчёт | Applications[application_id] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Application Id Flag` | Intermediate | Флаг по условию | Applications[application_id] | IF | Создайте меру. | High / Low |
| 10 | `Application Id Category` | Intermediate | Категоризация | Applications[application_id] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Application Id YTD` | Advanced | Накопленный итог | Applications[application_id], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Application Id LY` | Advanced | Прошлый год | Total Application Id, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 13. Payroll & Compensation

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Gross Salary` | Basic | Общая сумма | Payroll[gross_salary] | SUM | Создайте меру. | Общая сумма |
| 2 | `Payroll Count` | Basic | Количество строк | Payroll | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Gross Salary` | Basic | Уникальные значения | Payroll[gross_salary] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Gross Salary` | Basic | Среднее | Payroll[gross_salary] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Gross Salary` | Basic | Минимум | Payroll[gross_salary] | MIN | Создайте меру. | Минимум |
| 6 | `Max Gross Salary` | Basic | Максимум | Payroll[gross_salary] | MAX | Создайте меру. | Максимум |
| 7 | `Gross Salary per Record` | Intermediate | Значение на запись | Total Gross Salary, Payroll Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Gross Salary Iterated` | Intermediate | Построчный расчёт | Payroll[gross_salary] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Gross Salary Flag` | Intermediate | Флаг по условию | Payroll[gross_salary] | IF | Создайте меру. | High / Low |
| 10 | `Gross Salary Category` | Intermediate | Категоризация | Payroll[gross_salary] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Gross Salary YTD` | Advanced | Накопленный итог | Payroll[gross_salary], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Gross Salary LY` | Advanced | Прошлый год | Total Gross Salary, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 14. Banking Customer Activity

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Amount` | Basic | Общая сумма | Transactions[amount] | SUM | Создайте меру. | Общая сумма |
| 2 | `Transactions Count` | Basic | Количество строк | Transactions | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Amount` | Basic | Уникальные значения | Transactions[amount] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Amount` | Basic | Среднее | Transactions[amount] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Amount` | Basic | Минимум | Transactions[amount] | MIN | Создайте меру. | Минимум |
| 6 | `Max Amount` | Basic | Максимум | Transactions[amount] | MAX | Создайте меру. | Максимум |
| 7 | `Amount per Record` | Intermediate | Значение на запись | Total Amount, Transactions Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Amount Iterated` | Intermediate | Построчный расчёт | Transactions[amount] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Amount Flag` | Intermediate | Флаг по условию | Transactions[amount] | IF | Создайте меру. | High / Low |
| 10 | `Amount Category` | Intermediate | Категоризация | Transactions[amount] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Amount YTD` | Advanced | Накопленный итог | Transactions[amount], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Amount LY` | Advanced | Прошлый год | Total Amount, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 15. Insurance Portfolio

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Claim Amount` | Basic | Общая сумма | Claims[claim_amount] | SUM | Создайте меру. | Общая сумма |
| 2 | `Claims Count` | Basic | Количество строк | Claims | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Claim Amount` | Basic | Уникальные значения | Claims[claim_amount] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Claim Amount` | Basic | Среднее | Claims[claim_amount] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Claim Amount` | Basic | Минимум | Claims[claim_amount] | MIN | Создайте меру. | Минимум |
| 6 | `Max Claim Amount` | Basic | Максимум | Claims[claim_amount] | MAX | Создайте меру. | Максимум |
| 7 | `Claim Amount per Record` | Intermediate | Значение на запись | Total Claim Amount, Claims Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Claim Amount Iterated` | Intermediate | Построчный расчёт | Claims[claim_amount] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Claim Amount Flag` | Intermediate | Флаг по условию | Claims[claim_amount] | IF | Создайте меру. | High / Low |
| 10 | `Claim Amount Category` | Intermediate | Категоризация | Claims[claim_amount] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Claim Amount YTD` | Advanced | Накопленный итог | Claims[claim_amount], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Claim Amount LY` | Advanced | Прошлый год | Total Claim Amount, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 16. Logistics & Delivery

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Actual Days` | Basic | Общая сумма | Deliveries[actual_days] | SUM | Создайте меру. | Общая сумма |
| 2 | `Deliveries Count` | Basic | Количество строк | Deliveries | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Actual Days` | Basic | Уникальные значения | Deliveries[actual_days] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Actual Days` | Basic | Среднее | Deliveries[actual_days] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Actual Days` | Basic | Минимум | Deliveries[actual_days] | MIN | Создайте меру. | Минимум |
| 6 | `Max Actual Days` | Basic | Максимум | Deliveries[actual_days] | MAX | Создайте меру. | Максимум |
| 7 | `Actual Days per Record` | Intermediate | Значение на запись | Total Actual Days, Deliveries Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Actual Days Iterated` | Intermediate | Построчный расчёт | Deliveries[actual_days] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Actual Days Flag` | Intermediate | Флаг по условию | Deliveries[actual_days] | IF | Создайте меру. | High / Low |
| 10 | `Actual Days Category` | Intermediate | Категоризация | Deliveries[actual_days] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Actual Days YTD` | Advanced | Накопленный итог | Deliveries[actual_days], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Actual Days LY` | Advanced | Прошлый год | Total Actual Days, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 17. Warehouse & Inventory

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Quantity` | Basic | Общая сумма | Stock_Movements[quantity] | SUM | Создайте меру. | Общая сумма |
| 2 | `Stock_Movements Count` | Basic | Количество строк | Stock_Movements | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Quantity` | Basic | Уникальные значения | Stock_Movements[quantity] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Quantity` | Basic | Среднее | Stock_Movements[quantity] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Quantity` | Basic | Минимум | Stock_Movements[quantity] | MIN | Создайте меру. | Минимум |
| 6 | `Max Quantity` | Basic | Максимум | Stock_Movements[quantity] | MAX | Создайте меру. | Максимум |
| 7 | `Quantity per Record` | Intermediate | Значение на запись | Total Quantity, Stock_Movements Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Quantity Iterated` | Intermediate | Построчный расчёт | Stock_Movements[quantity] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Quantity Flag` | Intermediate | Флаг по условию | Stock_Movements[quantity] | IF | Создайте меру. | High / Low |
| 10 | `Quantity Category` | Intermediate | Категоризация | Stock_Movements[quantity] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Quantity YTD` | Advanced | Накопленный итог | Stock_Movements[quantity], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Quantity LY` | Advanced | Прошлый год | Total Quantity, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 18. Procurement & Suppliers

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Line Total` | Basic | Общая сумма | PO_Items[line_total] | SUM | Создайте меру. | Общая сумма |
| 2 | `PO_Items Count` | Basic | Количество строк | PO_Items | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Line Total` | Basic | Уникальные значения | PO_Items[line_total] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Line Total` | Basic | Среднее | PO_Items[line_total] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Line Total` | Basic | Минимум | PO_Items[line_total] | MIN | Создайте меру. | Минимум |
| 6 | `Max Line Total` | Basic | Максимум | PO_Items[line_total] | MAX | Создайте меру. | Максимум |
| 7 | `Line Total per Record` | Intermediate | Значение на запись | Total Line Total, PO_Items Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Line Total Iterated` | Intermediate | Построчный расчёт | PO_Items[line_total] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Line Total Flag` | Intermediate | Флаг по условию | PO_Items[line_total] | IF | Создайте меру. | High / Low |
| 10 | `Line Total Category` | Intermediate | Категоризация | PO_Items[line_total] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Line Total YTD` | Advanced | Накопленный итог | PO_Items[line_total], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Line Total LY` | Advanced | Прошлый год | Total Line Total, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 19. Marketing Campaign ROI

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Revenue` | Basic | Общая сумма | Conversions[revenue] | SUM | Создайте меру. | Общая сумма |
| 2 | `Conversions Count` | Basic | Количество строк | Conversions | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Revenue` | Basic | Уникальные значения | Conversions[revenue] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Revenue` | Basic | Среднее | Conversions[revenue] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Revenue` | Basic | Минимум | Conversions[revenue] | MIN | Создайте меру. | Минимум |
| 6 | `Max Revenue` | Basic | Максимум | Conversions[revenue] | MAX | Создайте меру. | Максимум |
| 7 | `Revenue per Record` | Intermediate | Значение на запись | Total Revenue, Conversions Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Revenue Iterated` | Intermediate | Построчный расчёт | Conversions[revenue] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Revenue Flag` | Intermediate | Флаг по условию | Conversions[revenue] | IF | Создайте меру. | High / Low |
| 10 | `Revenue Category` | Intermediate | Категоризация | Conversions[revenue] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Revenue YTD` | Advanced | Накопленный итог | Conversions[revenue], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Revenue LY` | Advanced | Прошлый год | Total Revenue, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 20. CRM Sales Pipeline

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Amount` | Basic | Общая сумма | Opportunities[amount] | SUM | Создайте меру. | Общая сумма |
| 2 | `Opportunities Count` | Basic | Количество строк | Opportunities | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Amount` | Basic | Уникальные значения | Opportunities[amount] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Amount` | Basic | Среднее | Opportunities[amount] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Amount` | Basic | Минимум | Opportunities[amount] | MIN | Создайте меру. | Минимум |
| 6 | `Max Amount` | Basic | Максимум | Opportunities[amount] | MAX | Создайте меру. | Максимум |
| 7 | `Amount per Record` | Intermediate | Значение на запись | Total Amount, Opportunities Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Amount Iterated` | Intermediate | Построчный расчёт | Opportunities[amount] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Amount Flag` | Intermediate | Флаг по условию | Opportunities[amount] | IF | Создайте меру. | High / Low |
| 10 | `Amount Category` | Intermediate | Категоризация | Opportunities[amount] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Amount YTD` | Advanced | Накопленный итог | Opportunities[amount], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Amount LY` | Advanced | Прошлый год | Total Amount, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 21. Email Marketing Performance

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Revenue` | Basic | Общая сумма | Conversions[revenue] | SUM | Создайте меру. | Общая сумма |
| 2 | `Conversions Count` | Basic | Количество строк | Conversions | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Revenue` | Basic | Уникальные значения | Conversions[revenue] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Revenue` | Basic | Среднее | Conversions[revenue] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Revenue` | Basic | Минимум | Conversions[revenue] | MIN | Создайте меру. | Минимум |
| 6 | `Max Revenue` | Basic | Максимум | Conversions[revenue] | MAX | Создайте меру. | Максимум |
| 7 | `Revenue per Record` | Intermediate | Значение на запись | Total Revenue, Conversions Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Revenue Iterated` | Intermediate | Построчный расчёт | Conversions[revenue] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Revenue Flag` | Intermediate | Флаг по условию | Conversions[revenue] | IF | Создайте меру. | High / Low |
| 10 | `Revenue Category` | Intermediate | Категоризация | Conversions[revenue] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Revenue YTD` | Advanced | Накопленный итог | Conversions[revenue], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Revenue LY` | Advanced | Прошлый год | Total Revenue, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 22. Social Media Engagement

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Count` | Basic | Общая сумма | Engagements[count] | SUM | Создайте меру. | Общая сумма |
| 2 | `Engagements Count` | Basic | Количество строк | Engagements | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Count` | Basic | Уникальные значения | Engagements[count] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Count` | Basic | Среднее | Engagements[count] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Count` | Basic | Минимум | Engagements[count] | MIN | Создайте меру. | Минимум |
| 6 | `Max Count` | Basic | Максимум | Engagements[count] | MAX | Создайте меру. | Максимум |
| 7 | `Count per Record` | Intermediate | Значение на запись | Total Count, Engagements Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Count Iterated` | Intermediate | Построчный расчёт | Engagements[count] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Count Flag` | Intermediate | Флаг по условию | Engagements[count] | IF | Создайте меру. | High / Low |
| 10 | `Count Category` | Intermediate | Категоризация | Engagements[count] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Count YTD` | Advanced | Накопленный итог | Engagements[count], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Count LY` | Advanced | Прошлый год | Total Count, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 23. Subscription Business

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Amount` | Basic | Общая сумма | Payments[amount] | SUM | Создайте меру. | Общая сумма |
| 2 | `Payments Count` | Basic | Количество строк | Payments | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Amount` | Basic | Уникальные значения | Payments[amount] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Amount` | Basic | Среднее | Payments[amount] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Amount` | Basic | Минимум | Payments[amount] | MIN | Создайте меру. | Минимум |
| 6 | `Max Amount` | Basic | Максимум | Payments[amount] | MAX | Создайте меру. | Максимум |
| 7 | `Amount per Record` | Intermediate | Значение на запись | Total Amount, Payments Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Amount Iterated` | Intermediate | Построчный расчёт | Payments[amount] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Amount Flag` | Intermediate | Флаг по условию | Payments[amount] | IF | Создайте меру. | High / Low |
| 10 | `Amount Category` | Intermediate | Категоризация | Payments[amount] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Amount YTD` | Advanced | Накопленный итог | Payments[amount], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Amount LY` | Advanced | Прошлый год | Total Amount, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 24. Mobile App Analytics

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Duration Minutes` | Basic | Общая сумма | Sessions[duration_minutes] | SUM | Создайте меру. | Общая сумма |
| 2 | `Sessions Count` | Basic | Количество строк | Sessions | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Duration Minutes` | Basic | Уникальные значения | Sessions[duration_minutes] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Duration Minutes` | Basic | Среднее | Sessions[duration_minutes] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Duration Minutes` | Basic | Минимум | Sessions[duration_minutes] | MIN | Создайте меру. | Минимум |
| 6 | `Max Duration Minutes` | Basic | Максимум | Sessions[duration_minutes] | MAX | Создайте меру. | Максимум |
| 7 | `Duration Minutes per Record` | Intermediate | Значение на запись | Total Duration Minutes, Sessions Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Duration Minutes Iterated` | Intermediate | Построчный расчёт | Sessions[duration_minutes] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Duration Minutes Flag` | Intermediate | Флаг по условию | Sessions[duration_minutes] | IF | Создайте меру. | High / Low |
| 10 | `Duration Minutes Category` | Intermediate | Категоризация | Sessions[duration_minutes] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Duration Minutes YTD` | Advanced | Накопленный итог | Sessions[duration_minutes], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Duration Minutes LY` | Advanced | Прошлый год | Total Duration Minutes, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 25. Customer Support SLA

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Response Minutes` | Basic | Общая сумма | Responses[response_minutes] | SUM | Создайте меру. | Общая сумма |
| 2 | `Responses Count` | Basic | Количество строк | Responses | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Response Minutes` | Basic | Уникальные значения | Responses[response_minutes] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Response Minutes` | Basic | Среднее | Responses[response_minutes] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Response Minutes` | Basic | Минимум | Responses[response_minutes] | MIN | Создайте меру. | Минимум |
| 6 | `Max Response Minutes` | Basic | Максимум | Responses[response_minutes] | MAX | Создайте меру. | Максимум |
| 7 | `Response Minutes per Record` | Intermediate | Значение на запись | Total Response Minutes, Responses Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Response Minutes Iterated` | Intermediate | Построчный расчёт | Responses[response_minutes] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Response Minutes Flag` | Intermediate | Флаг по условию | Responses[response_minutes] | IF | Создайте меру. | High / Low |
| 10 | `Response Minutes Category` | Intermediate | Категоризация | Responses[response_minutes] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Response Minutes YTD` | Advanced | Накопленный итог | Responses[response_minutes], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Response Minutes LY` | Advanced | Прошлый год | Total Response Minutes, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 26. Student Academic Performance

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Score` | Basic | Общая сумма | Grades[score] | SUM | Создайте меру. | Общая сумма |
| 2 | `Grades Count` | Basic | Количество строк | Grades | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Score` | Basic | Уникальные значения | Grades[score] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Score` | Basic | Среднее | Grades[score] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Score` | Basic | Минимум | Grades[score] | MIN | Создайте меру. | Минимум |
| 6 | `Max Score` | Basic | Максимум | Grades[score] | MAX | Создайте меру. | Максимум |
| 7 | `Score per Record` | Intermediate | Значение на запись | Total Score, Grades Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Score Iterated` | Intermediate | Построчный расчёт | Grades[score] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Score Flag` | Intermediate | Флаг по условию | Grades[score] | IF | Создайте меру. | High / Low |
| 10 | `Score Category` | Intermediate | Категоризация | Grades[score] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Score YTD` | Advanced | Накопленный итог | Grades[score], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Score LY` | Advanced | Прошлый год | Total Score, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 27. Online Learning Platform

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Progress Id` | Basic | Общая сумма | Progress[progress_id] | SUM | Создайте меру. | Общая сумма |
| 2 | `Progress Count` | Basic | Количество строк | Progress | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Progress Id` | Basic | Уникальные значения | Progress[progress_id] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Progress Id` | Basic | Среднее | Progress[progress_id] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Progress Id` | Basic | Минимум | Progress[progress_id] | MIN | Создайте меру. | Минимум |
| 6 | `Max Progress Id` | Basic | Максимум | Progress[progress_id] | MAX | Создайте меру. | Максимум |
| 7 | `Progress Id per Record` | Intermediate | Значение на запись | Total Progress Id, Progress Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Progress Id Iterated` | Intermediate | Построчный расчёт | Progress[progress_id] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Progress Id Flag` | Intermediate | Флаг по условию | Progress[progress_id] | IF | Создайте меру. | High / Low |
| 10 | `Progress Id Category` | Intermediate | Категоризация | Progress[progress_id] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Progress Id YTD` | Advanced | Накопленный итог | Progress[progress_id], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Progress Id LY` | Advanced | Прошлый год | Total Progress Id, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 28. Hospital Operations

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Cost` | Basic | Общая сумма | Treatments[cost] | SUM | Создайте меру. | Общая сумма |
| 2 | `Treatments Count` | Basic | Количество строк | Treatments | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Cost` | Basic | Уникальные значения | Treatments[cost] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Cost` | Basic | Среднее | Treatments[cost] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Cost` | Basic | Минимум | Treatments[cost] | MIN | Создайте меру. | Минимум |
| 6 | `Max Cost` | Basic | Максимум | Treatments[cost] | MAX | Создайте меру. | Максимум |
| 7 | `Cost per Record` | Intermediate | Значение на запись | Total Cost, Treatments Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Cost Iterated` | Intermediate | Построчный расчёт | Treatments[cost] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Cost Flag` | Intermediate | Флаг по условию | Treatments[cost] | IF | Создайте меру. | High / Low |
| 10 | `Cost Category` | Intermediate | Категоризация | Treatments[cost] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Cost YTD` | Advanced | Накопленный итог | Treatments[cost], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Cost LY` | Advanced | Прошлый год | Total Cost, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 29. Fleet & Transportation

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Distance Km` | Basic | Общая сумма | Trips[distance_km] | SUM | Создайте меру. | Общая сумма |
| 2 | `Trips Count` | Basic | Количество строк | Trips | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Distance Km` | Basic | Уникальные значения | Trips[distance_km] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Distance Km` | Basic | Среднее | Trips[distance_km] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Distance Km` | Basic | Минимум | Trips[distance_km] | MIN | Создайте меру. | Минимум |
| 6 | `Max Distance Km` | Basic | Максимум | Trips[distance_km] | MAX | Создайте меру. | Максимум |
| 7 | `Distance Km per Record` | Intermediate | Значение на запись | Total Distance Km, Trips Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Distance Km Iterated` | Intermediate | Построчный расчёт | Trips[distance_km] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Distance Km Flag` | Intermediate | Флаг по условию | Trips[distance_km] | IF | Создайте меру. | High / Low |
| 10 | `Distance Km Category` | Intermediate | Категоризация | Trips[distance_km] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Distance Km YTD` | Advanced | Накопленный итог | Trips[distance_km], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Distance Km LY` | Advanced | Прошлый год | Total Distance Km, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.


### Вариант 30. Municipal Services

| № | Мера | Уровень | Цель | Поля | Функции | Задание | Ожидаемый результат |
|---:|---|---|---|---|---|---|---|
| 1 | `Total Resolution Days` | Basic | Общая сумма | Resolutions[resolution_days] | SUM | Создайте меру. | Общая сумма |
| 2 | `Resolutions Count` | Basic | Количество строк | Resolutions | COUNTROWS | Создайте меру. | Количество записей |
| 3 | `Distinct Resolution Days` | Basic | Уникальные значения | Resolutions[resolution_days] | DISTINCTCOUNT | Создайте меру. | Число уникальных значений |
| 4 | `Average Resolution Days` | Basic | Среднее | Resolutions[resolution_days] | AVERAGE | Создайте меру. | Среднее значение |
| 5 | `Min Resolution Days` | Basic | Минимум | Resolutions[resolution_days] | MIN | Создайте меру. | Минимум |
| 6 | `Max Resolution Days` | Basic | Максимум | Resolutions[resolution_days] | MAX | Создайте меру. | Максимум |
| 7 | `Resolution Days per Record` | Intermediate | Значение на запись | Total Resolution Days, Resolutions Count | DIVIDE | Создайте меру. | Значение на запись |
| 8 | `Resolution Days Iterated` | Intermediate | Построчный расчёт | Resolutions[resolution_days] | SUMX | Создайте меру. | Сумма построчных значений |
| 9 | `Resolution Days Flag` | Intermediate | Флаг по условию | Resolutions[resolution_days] | IF | Создайте меру. | High / Low |
| 10 | `Resolution Days Category` | Intermediate | Категоризация | Resolutions[resolution_days] | SWITCH | Создайте меру. | Low / Medium / High |
| 11 | `Resolution Days YTD` | Advanced | Накопленный итог | Resolutions[resolution_days], Calendar[date] | TOTALYTD | Создайте меру. | Накопленное значение |
| 12 | `Resolution Days LY` | Advanced | Прошлый год | Total Resolution Days, Calendar[date] | CALCULATE, SAMEPERIODLASTYEAR | Создайте меру. | Значение за прошлый год |

**Требование:** создайте все меры через `New Measure`, объясните назначение каждой и отформатируйте результат.
