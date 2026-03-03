# Class TrakerDB

## методы:

* `CreateDatabase()`

* `CreateTables()`

* `FillingUser(string UserName, string Connect, DateTime datetime)`

## Функционал:

* `CreateDatabase()` Нужен для создания самой базы данных _(TrackerDB)_

* `CreateTables()` Нужен для создания таблиц в базе данных _(Users,TrackerData)_

* столбцы в таблице Users: Id _(выдаётся сам)_, UserName _(строка 90 символов)_, Connect (строка 90 сим.), DateTime _(дата и время)_.

* столбцы в таблице TrackerData: NameApplication _(строка 90 сим)_, TimeUse_(время)_,
LaunchDate _(дата)_, ClosingDate _(время)_. 

* `FillingUser(string UserName, string Connect, DateTime datetime)` Передаёт данные
в таблицу User _(Имя пользователя,Подключился или отключился,Дата и время)_

* передавать данные в таком виде: `TrakerBD.FillingUser("Иван","Подключился",dt)`;

### dt здесь это дата и время: 

* `DateTime dt = DateTime.Parse("2023-10-25 14:33:03");`
