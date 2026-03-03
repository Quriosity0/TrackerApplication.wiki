# Class TrakerDB

## методы:

* `CreateDatabase()`

* `CreateTables()`

* `FillingUser(string UserName, string Connect, DateTime datetime)`

## Функционал:

* `CreateDatabase()` Нужен для создания самой базы данных _(TrackerDB)_

*``ClearAllData()` Нужен для полной очистки данных в БД

* `CreateTables()` Нужен для создания таблиц в базе данных _(Users,TrackerData)_

* столбцы в таблице Users: Id _(выдаётся сам)_, UserName _(строка 90 символов)_, Connect (строка 90 сим.), DateTime _(дата и время)_.

* столбцы в таблице TrackerData: NameApplication _(строка 90 сим)_, TimeUse_(время)_,
LaunchDate _(дата)_, ClosingDate _(время)_. 

* `FillingUser(string UserName, string Connect, DateTime datetime)` Передаёт данные
в таблицу User _(Имя пользователя,Подключился или отключился,Дата и время)_

* передавать данные в таком виде: `TrakerBD.FillingUser("Иван","Подключился",dt)`;

### dt здесь это дата и время: 

* `DateTime dt = DateTime.Parse("2023-10-25 14:33:03");`

## Табличка Users

<img width="544" height="50" alt="изображение" src="https://github.com/user-attachments/assets/20c90cbc-f1a4-47e2-922a-fae79a990ae4" />

* id **заполняется автоматически**

* UserName тип данных строка(**string**)

* Connect тип данных строка(**string**)

* DateTime тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

## Табличка TrackerData

<img width="442" height="53" alt="изображение" src="https://github.com/user-attachments/assets/014e9a6b-cfdd-42fd-9d94-856bae7cce99" />

* NameApplication тип данных строка (**string**)

* TimeUse тип данных число (**int**)

* LaunchDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

* ClosingDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")
