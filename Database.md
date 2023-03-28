## Сущности в базе данных
# Сущность Owner
  * `id` - Серийный номер BIGINT PRIMARY KEY,
  * `chatId` - Телеграм BIGINT NOT NULL UNIQUE,
  *  `firstname` - Имя  VARCHAR,
  * `lastname`  - Фамилия VARCHAR,
  * ` username` - Телеграм имя пользователя VARCHAR,
  *  `phone_number` - Номер телефона  VARCHAR,
  * `date_registration` - Дата регистрации DATE,
  * `last_action` - Последное действие VARCHAR,
  * ` registration` - зарегистрирован BOOLEAN,
  * `state` - состояние VARCHAR,
  * ` cat_id `- id кошки BIGINT REFERENCES cat(id),
  * `dog_id` - id собаки BIGINT REFERENCES dog(id)
   
    