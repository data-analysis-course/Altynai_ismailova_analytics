# Вариант 18. Procurement & Suppliers

Роль: Junior BI Analyst. Период данных: 2025-01-01 — 2026-12-31.

| Файл | Строк | Столбцов | Поля |
|---|---:|---:|---|
| Suppliers.csv | 50 | 4 | supplier_id, supplier_name, country, reliability_score |
| Categories.csv | 12 | 2 | category_id, category_name |
| Products.csv | 250 | 4 | product_id, product_name, category_id, unit_cost |
| Purchase_Orders.csv | 800 | 5 | po_id, supplier_id, order_date, status, expected_delivery_days |
| PO_Items.csv | 2000 | 6 | po_item_id, po_id, product_id, quantity, unit_cost, line_total |
| Deliveries.csv | 800 | 5 | delivery_id, po_id, delivery_date, actual_delivery_days, delivery_status |
| Calendar.csv | 730 | 8 | date, year, quarter, month_number, month_name, week_number, day_name, is_weekend |

Основная fact table: `PO_Items`; основной показатель: `line_total`.

Задание (кратко): Data Understanding → Power Query (типы, дубликаты, пропуски, Merge) → модель Star Schema с Calendar → 12 DAX-мер (6 Basic, 4 Intermediate, 2 Advanced) → 3 страницы Dashboard → 5–7 бизнес-ответов, 5 выводов, 3 рекомендации → защита (.pbix). Связи студент определяет самостоятельно по ключам `*_id`.
