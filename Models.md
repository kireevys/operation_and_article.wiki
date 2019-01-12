# База данных

## Состав БД

***

### Места хранения - warehouse
Таблица содержит поля:

1. id_ws | INTEGER PRIMARY KEY AUTOINCREMENT  | Идентификатор МХ
2. code| text                                | Уникальный код МХ
3. name| text                                | Уникальное имя МХ
4. id_higher| integer                        | Идентификатор родителя