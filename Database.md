## Сущности в базе данных
# Сущность Owner
  * `id` - Серийный номер BIGINT PRIMARY KEY,
  * `chatId` - Телеграм id BIGINT NOT NULL UNIQUE,
  *  `firstname` - Имя  VARCHAR,
  * `lastname`  - Фамилия VARCHAR,
  * ` username` - Имя пользователя Телеграм VARCHAR,
  *  `phone_number` - Номер телефона  VARCHAR,
  * `date_registration` - Дата регистрации DATE,
  * `last_action` - Последное действие VARCHAR,
  * ` registration` - Зарегистрирован BOOLEAN,
  * `state` - Состояние VARCHAR,
  * ` cat_id `- id кошки BIGINT REFERENCES cat(id),
  * `dog_id` - id собаки BIGINT REFERENCES dog(id)

# Сущность Cat/Dog
  * `id` - Серийный номер BIGINT PRIMARY KEY,
  * `name` - Имя кошки/собаки VARCHAR  NOT NULL,
  * `adopted` -  Усыновлен BOOLEAN,
  * `date_adoption` - Дата усыновления DATE,
  * `attempt` - Попытки INTEGER DEFAULT 1,
  * `test_period ` - Тестовый период INTEGER DEFAULT 30

# Сущность Vounteer
* `id` - Серийный номер BIGINT PRIMARY KEY,
* `chatId` - Телеграм id BIGINT NOT NULL UNIQUE,    
* `username` - Имя пользователя Телеграм VARCHAR,  
* `tasks` - Список задач Set<Task>    
    
# Сущность Report
  * `id` - Серийный номер BIGINT PRIMARY KEY, 
  * `chatId` - Телеграм id BIGINT NOT NULL UNIQUE,
  * `dateReport` - Дата отчета DATE,
  * `healthStatus` - Cостояние здоровья TEXT,
  * `fileId` -  id файла VARCHAR

# Сущность Task
 * `id` - Серийный номер BIGINT PRIMARY KEY,
 * `done` - Сделано BOOLEAN,
 * `blackList` - черный список BLACKLIST, 
 * `volunteer` - волонтер VOLUNTEER

# Сущность Blacklist
* `id` - Серийный номер BIGINT PRIMARY KEY,
* `chatId` - Телеграм id BIGINT NOT NULL UNIQUE, 
* `username` - Имя пользователя Телеграм VARCHAR


   



   
    