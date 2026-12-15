# Группа: ИКТГ-2522
Владелец репозитория: Калганова Екатерина\
Состав коллектива: Калганова Екатерина, Пимахина Юлия\
Вариант №5\
Тема: провиант 

## Структура базы данных

Файл базы данных: `lab_s3b11/proviant_db`  
Таблица: `proviant`

| Поле | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY NOT NULL` | Уникальный идентификатор записи |
| `name` | `VARCHAR(30)` | — | Название продукта |
| `category` | `VARCHAR(30)` | — | Категория продукта |
| `price` | `FLOAT` | — | Цена (руб.) |
| `weight` | `INTEGER` | — | Вес (г) |

### Итоговое содержимое базы данных (`SELECT * FROM proviant;`)

```text
1|хлеб|выпечка|55.5|400
2|молоко|молочное|89.0|900
3|яблоки|фрукты|120.0|1000
4|гречка|крупы|95.5|800
5|курица|мясо|350.0|1000
6|липтон|напитки|180.0|100
7|Сыр|Молочное|250.0|200
8|кефир|молочное|75.0|900
9|рис|крупы|110.0|800
10|бананы|фрукты|140.0|1000
11|батон|выпечка|45.0|350
```
### Задания 1-2 (Подготовка каталога и запуск SQLite)
```text
mkdir lab_s3b11
cd lab_s3b11
sqlite3 proviant_db
```
### Задание 3 (Создание таблицы)
```text
CREATE TABLE proviant(id INTEGER PRIMARY KEY NOT NULL, name VARCHAR(30), category VARCHAR(30), price FLOAT, weight INTEGER);
.tables
```
### Результат
```text
proviant
```
### Задание 4 (Добавление 6 записей)
```text
CREATE TABLE proviant(id INTEGER PRIMARY KEY NOT NULL, name VARCHAR(30), category VARCHAR(30), price FLOAT, weight INTEGER);

INSERT INTO proviant(id, name, category, price, weight) VALUES(1, 'хлеб', 'выпечка', 55.5, 400);
INSERT INTO proviant(id, name, category, price, weight) VALUES(2, 'молоко', 'молочное', 89.0, 900);
INSERT INTO proviant(id, name, category, price, weight) VALUES(3, 'яблоки', 'фрукты', 120.0, 1000);
INSERT INTO proviant(id, name, category, price, weight) VALUES(4, 'гречка', 'крупы', 95.5, 800);
INSERT INTO proviant(id, name, category, price, weight) VALUES(5, 'курица', 'мясо', 350.0, 1000);
INSERT INTO proviant(id, name, category, price, weight) VALUES(6, 'липтон', 'напитки', 180.0, 100);
.quit
```
### Задание 5 (Просмотр содержимого всех полей)
```text
SELECT * FROM proviant;
```
### Результат
```text
1|хлеб|выпечка|55.5|400
2|молоко|молочное|89.0|900
3|яблоки|фрукты|120.0|1000
4|гречка|крупы|95.5|800
5|курица|мясо|350.0|1000
6|липтон|напитки|180.0|100
```
### Задание 6 (Сортировка по возрастанию и убыванию)
```text
SELECT * FROM proviant ORDER BY price ASC;
SELECT * FROM proviant ORDER BY price DESC;
```
### Результат (по возрастанию)
```text
1|хлеб|выпечка|55.5|400
2|молоко|молочное|89.0|900
4|гречка|крупы|95.5|800
3|яблоки|фрукты|120.0|1000
6|липтон|напитки|180.0|100
5|курица|мясо|350.0|1000
```
### Результат (по убыванию)
```text
5|курица|мясо|350.0|1000
6|липтон|напитки|180.0|100
3|яблоки|фрукты|120.0|1000
4|гречка|крупы|95.5|800
2|молоко|молочное|89.0|900
1|хлеб|выпечка|55.5|400
```
### Задание 7 (Выборка с одним условием (цена > 100))
```text
SELECT name, price FROM proviant WHERE price > 100;
```
### Результат
```text
яблоки|120.0
курица|350.0
липтон|180.0
```
### Задание 8 (Выборка с двумя условиями (цена > 80 и вес <= 900))
```text
SELECT name, price, weight FROM proviant WHERE price > 80 and weight <= 900;
```
### Результат
```text
молоко|89.0|900
гречка|95.5|800
липтон|180.0|100
```
### Задание 9 (Добавление еще одной записи)
```text
INSERT INTO proviant(id, name, category, price, weight) VALUES(7, 'Сыр', 'Деликатесы', 250.0, 200);
```
### Задание 10 (Редактирование записи для появления дубликатов)
```text
UPDATE proviant SET category = 'Молочное' WHERE name = 'Сыр';
SELECT id, name, category FROM proviant WHERE name = 'Сыр';
```
### Результат
```text
7|Сыр|Молочное
```
### Задание 11 (Подсчет различных значений и повторений)
```text
SELECT DISTINCT category FROM proviant;
SELECT category, COUNT(id) FROM proviant GROUP BY category;
SELECT COUNT(category) FROM proviant WHERE category = 'Молочное';
```
### Результат
```text
-- Уникальные категории (6 шт.):
выпечка
Молочное
фрукты
крупы
мясо
напитки

-- Группировка по категориям:
выпечка|1
крупы|1
Молочное|2
мясо|1
напитки|1
фрукты|1

-- Количество записей со значением 'Молочное':
2
```
### Задание 12 (Подсчет записей, удаление одной и повторный подсчет)
```text
SELECT COUNT(id) FROM proviant;
DELETE FROM proviant WHERE name = 'липтон';
SELECT COUNT(id) FROM proviant;
```
### Результат
```text
11
10
```
### Задание 13 (Завершение работы и проверка файла БД)
```text
.quit
ls -lh proviant_db
cat proviant_db
```
### Результат
<img width="398" height="42" alt="изображение" src="https://github.com/user-attachments/assets/489eb3eb-7f57-4db1-aede-fb3ac9bf4f05" />


### Задание 15 (Дополнение БД до 10 записей)
```text
INSERT INTO proviant(id, name, category, price, weight) VALUES(8, 'кефир', 'Молочное', 75.0, 900);
INSERT INTO proviant(id, name, category, price, weight) VALUES(9, 'рис', 'крупы', 110.0, 800);
INSERT INTO proviant(id, name, category, price, weight) VALUES(10, 'бананы', 'фрукты', 140.0, 1000);
INSERT INTO proviant(id, name, category, price, weight) VALUES(11, 'батон', 'выпечка', 45.0, 350);
SELECT COUNT(id) FROM proviant;
```
### Результат 
```text
10
```
### Заключение
В ходе лабораторной работы были изучены основы работы с реляционной СУБД SQLite через командную строку и базовые операторы языка SQL. Создана база данных по теме «Провиант», отработаны операции создания таблицы (CREATE TABLE), вставки (INSERT), выборки (SELECT), сортировки (ORDER BY), фильтрации (WHERE), обновления (UPDATE), удаления (DELETE), группировки (GROUP BY) и агрегирования (COUNT).

P.S. сервер ВУЗа не подключается к серверам github, это будет как-то фиксится или из-за нынешних блокировок пока никак? до этого тоже в октябре-ноябре была такая проблема, но она решалась с помощью прекрасного трехбуквенного подключения, сейчас же и такой способ перестал работать(
