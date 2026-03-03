# Class TrakerDB

## методы:

* `CreateDatabase()`

* `CreateTables()`

* `ClearAllData()`

* `FillingUser(string UserName, string Connect, DateTime datetime)`

## Функционал:

* `CreateDatabase()` Нужен для создания самой базы данных _(TrackerDB)_

* `CreateTables()` Нужен для создания таблиц в базе данных _(Users,TrackerData)_

* `ClearAllData()` Нужен для полной очистки данных в БД

* `FillingUser(string UserName, string Connect, DateTime datetime)` Передаёт данные
в таблицу User _(Имя пользователя,Подключился или отключился,Дата и время)_

* передавать данные в таком виде: `TrakerBD.FillingUser("Иван","Подключился",dt)`;

### dt здесь это дата и время: 

* `DateTime dt = DateTime.Parse("2023-10-25 14:33:03");`

## Табличка Users

<img width="544" height="50" alt="изображение" src="https://github.com/user-attachments/assets/20c90cbc-f1a4-47e2-922a-fae79a990ae4" />

* id **заполняется автоматически**

* UserName тип данных строка(**string 90 сим.**)

* Connect тип данных строка(**string 90 сим.**)

* DateTime тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

## Табличка TrackerData

<img width="442" height="53" alt="изображение" src="https://github.com/user-attachments/assets/014e9a6b-cfdd-42fd-9d94-856bae7cce99" />

* NameApplication тип данных строка (**string 90 сим.**)

* TimeUse тип данных число (**int**)

* LaunchDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

* ClosingDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")
