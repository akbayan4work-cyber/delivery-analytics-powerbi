# Модель данных, Power Query и DAX

## Модель

Схема строится вокруг таблицы заказов `rides`. Все связи «многие к одному», фильтрация в одну сторону.

```mermaid
erDiagram
    rides }o--|| cities : "город"
    rides }o--o| riders : "клиент"
    rides }o--o| drivers : "курьер"
    rides }o--o| delivery_tariffs : "тариф"
    rides }o--o| ride_cancel_reasons : "причина отмены"
    ride_events }o--|| rides : "события"
    ride_points }o--|| rides : "точки маршрута"
    ride_prices |o--|| rides : "цена"
```

| Таблица | Что в одной строке |
|---|---|
| `rides` | заказ, центр модели |
| `ride_events` | событие заказа: поиск курьера, принятие, отказ |
| `ride_points` | точка маршрута |
| `ride_prices` | цена заказа и её составляющие |
| `riders`, `drivers` | клиент, курьер |
| `cities`, `delivery_tariffs`, `ride_cancel_reasons` | справочники городов, тарифов и причин отмен |

Клиенты и курьеры в `ride_events` намеренно не связаны со справочниками, иначе между таблицами появляются двойные пути.

## Power Query

**Загрузка CSV.** В выгрузке каждая строка целиком обёрнута в кавычки, поэтому файл читается в два прохода.

```powerquery
// fxLoadCsv
(path as text) as table =>
let
    Raw = Csv.Document(File.Contents(path),
        [Delimiter="#(tab)", Columns=1, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    Text = Text.Combine(Raw[Column1], "#(lf)"),
    Parsed = Csv.Document(Text, [Delimiter=",", QuoteStyle=QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Parsed, [PromoteAllScalars=true])
in
    Promoted
```

**Даты.** Функция переводит «января 9, 2026, 7:25 PM» в тип datetime и сдвигает время из UTC в местное (+5 часов).

```powerquery
// fxDate
(t as nullable text) as nullable datetime =>
if t = null or t = "" then null else
let
    months = [января=1, февраля=2, марта=3, апреля=4, мая=5, июня=6,
              июля=7, августа=8, сентября=9, октября=10, ноября=11, декабря=12],
    p  = Text.Split(Text.Trim(t), " "),
    m  = Record.Field(months, p{0}),
    d  = Number.From(Text.Remove(p{1}, ",")),
    y  = Number.From(Text.Remove(p{2}, ",")),
    hm = Text.Split(p{3}, ":"),
    h  = Number.Mod(Number.From(hm{0}), 12) + (if p{4} = "PM" then 12 else 0)
in
    #datetime(y, m, d, h, Number.From(hm{1}), 0) + #duration(0, 5, 0, 0)
```

**Флаги.** Исходные значения не меняются: спорные записи отмечаются отдельными столбцами.

| Столбец | Правило |
|---|---|
| Тест | в комментарии отмены есть «тест» или «test» |
| Выполнен | статус начинается с `ride_completed` |
| Дистанция_ок | больше 0 и меньше 100 км |
| Время_ок | больше 0 и меньше 300 минут |
| Ручной_заказ | личный заказ за наличные без клиента |

## DAX

Вычисляемые столбцы таблицы `rides`:

```dax
Назначение_мин =
VAR t = CALCULATE(MIN(ride_events[Created At]),
          ride_events[Event] = "driver_accepted")
RETURN IF(NOT ISBLANK(t), DATEDIFF(rides[Created At], t, MINUTE))

Точек_доставки =
CALCULATE(COUNTROWS(ride_points),
          ride_points[Point Type] IN {"intermediate", "final"})
```

Основные меры:

```dax
Заказов = COUNTROWS(rides)

Выполнено = CALCULATE(COUNTROWS(rides), rides[Выполнен] = TRUE())

Отменено = [Заказов] - [Выполнено]

% отмен = DIVIDE([Отменено], [Заказов])

GMV = CALCULATE(SUM(ride_prices[Total]), rides[Выполнен] = TRUE())

Средний чек = DIVIDE([GMV], [Выполнено])

Комиссия = [GMV] * 0.10

Клиентов = DISTINCTCOUNTNOBLANK(rides[Rider ID])

Курьеров =
CALCULATE(DISTINCTCOUNTNOBLANK(rides[Driver ID]), rides[Выполнен] = TRUE())
```
