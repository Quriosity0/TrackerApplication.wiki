Class TrakerDB
методы:
CreateDatabase()
CreateTables()
FillingUser(string UserName, string Connect, DateTime datetime)
Функционал:
CreateDatabase() Нужен для создания самой базы данных (TrackerDB)
CreateTables() Нужен для создания таблиц в базе данных (Users,TrackerData)
столбцы в таблице Users: Id (выдаётся сам), UserName (строка 90 символов),Connect (строка 90 сим.) DateTime (дата и время).
столбцы в таблице TrackerData: NameApplication (строка 90 сим), TimeUse(время),
LauncDate (дата), ClosingDate (время). 
FillingUser(string UserName, string Connect, DateTime datetime) Передаёт данные
в таблицу User(Имя поль.,Подключился или отключился,Дата и время)
передовать данные в таком виде: TrakerBD.FillingUser("Иван","Подключился",dt);
dt здесь это дата и время: 
(DateTime dt = DateTime.Parse("2023-10-25 14:33:03");)
