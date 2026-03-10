# Class TrakerDB

## методы:

* `CreateDatabase()`

* `CreateTables()`

* `ClearAllData()`

* `FillingUser(string UserName, string Connect, DateTime datetime)`

* `FillingTrackerData(int Id, string NameApplication, int TimeUse, DateTime LaunchDate, DateTime ClosingDate)`

* `GetDataUsers(int Id)` (**Id user**)

* `GetTrackerData(int id)` (**Id user**)

* `GetName()`

* `GetPassword()`

## Функционал:

* `CreateDatabase()` Нужен для создания самой базы данных _(TrackerDB)_

* `CreateTables()` Нужен для создания таблиц в базе данных _(Users,TrackerData)_

* `ClearAllData()` Нужен для полной очистки данных в БД

* `FillingUser(string UserName, string Connect, DateTime datetime)` Передаёт данные
в таблицу User _(Имя пользователя,Подключился или отключился,Дата и время)_

* передавать данные в таком виде: `TrakerBD.FillingUser("Иван","Подключился",dt)`;

### dt здесь это дата и время: 

* `DateTime dt = DateTime.Parse("2023-10-25 14:33:03");`

* `FillingTrackerData()` передаёт данные в таблицу **TrackerData** 

* передавать данные в таком виде: FillingTrackerData(1, "дв", 33, dt, dt);

### dt здесь это дата и время:

* `GetDataUsers()` Возвращает данные из таблички Userы по Id пользователя

* `GetTrackerData()` Возвращает данные из таблички TrackerData по Id пользователя

* `GetName` Возвращает список всех имён

* `GetPassword` Возвращает список всех паролей

### Код-затычка (можно использовать как шаблон)

<img width="409" height="321" alt="изображение" src="https://github.com/user-attachments/assets/a4516f61-62d0-47a5-a6a1-8adc98eb7279" />

* `ClearAllData()` Нужен для очистки всей базы данных **(На данный момент сломан)**

## Табличка Users

<img width="504" height="45" alt="изображение" src="https://github.com/user-attachments/assets/bc894932-b691-4185-bc15-54321b6ba6af" />

* id **заполняется автоматически**

* UserName тип данных строка(**string 90 сим.**)

* UserPassword тип данных строка(**string 8 сим.**)

* Connect тип данных строка(**string 90 сим.**)

* DateTime тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

## Табличка TrackerData

<img width="544" height="50" alt="изображение" src="https://github.com/user-attachments/assets/f608cb22-6957-4093-abc8-73bbd493d4d2" />

* IdUser тип данных (**int**) должен совпадать с Id Usera если id 1 то и у его данных if 1

* NameApplication тип данных строка (**string 90 сим.**)

* TimeUse тип данных число (**int**)

* LaunchDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")

* ClosingDate тип данных дата и время (**DataTime**) заполнение в виде ("2023-10-25 14:33:03")
