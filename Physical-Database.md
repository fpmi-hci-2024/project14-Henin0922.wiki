# Проектирование физической модели базы данных

## 1. Введение
Данный документ описывает физическую модель базы данных для блога о китайской и белорусской кухне. Модель разработана для обеспечения эффективного хранения и управления рецептами, ингредиентами и пользовательским контентом.

## 2. Логическая модель
### 2.1 Описание сущностей

| Сущность | Описание |
|----------|----------|
| dishes | Хранит информацию о блюдах |
| ingredients | Содержит данные об ингредиентах |
| recipe_steps | Описывает шаги приготовления |
| categories | Категории блюд |
| users | Информация о пользователях |
| comments | Комментарии к блюдам |

### 2.2 Атрибуты сущностей

#### Таблица dishes:
- id: Уникальный идентификатор блюда
- name: Название блюда
- name_cn: Название на китайском
- name_by: Название на белорусском
- cuisine_type: Тип кухни
- description: Описание блюда
- cooking_time: Время приготовления
- difficulty: Сложность приготовления

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!define table(x) class x << (T,#FFAAAA) >>
!define primary_key(x) <u>x</u>
hide methods
hide stereotypes

table(dishes) {
  primary_key(id): INT
  name: VARCHAR(255)
  name_cn: VARCHAR(255)
  name_by: VARCHAR(255)
  cuisine_type: ENUM('Chinese', 'Belarusian')
  description: TEXT
  description_cn: TEXT
  description_by: TEXT
  cooking_time: INT
  difficulty: ENUM('Easy', 'Medium', 'Hard')
  created_at: TIMESTAMP
}

table(ingredients) {
  primary_key(id): INT
  name: VARCHAR(255)
  name_cn: VARCHAR(255)
  name_by: VARCHAR(255)
  description: TEXT
  unit: VARCHAR(50)
}

table(dish_ingredients) {
  primary_key(id): INT
  dish_id: INT
  ingredient_id: INT
  amount: DECIMAL(10,2)
}

table(recipe_steps) {
  primary_key(id): INT
  dish_id: INT
  step_number: INT
  instruction: TEXT
  instruction_cn: TEXT
  instruction_by: TEXT
  image_url: VARCHAR(255)
}

table(categories) {
  primary_key(id): INT
  name: VARCHAR(255)
  name_cn: VARCHAR(255)
  name_by: VARCHAR(255)
  description: TEXT
}

table(dish_categories) {
  primary_key(id): INT
  dish_id: INT
  category_id: INT
}

table(comments) {
  primary_key(id): INT
  dish_id: INT
  user_id: INT
  content: TEXT
  rating: INT
  created_at: TIMESTAMP
}

table(users) {
  primary_key(id): INT
  username: VARCHAR(255)
  email: VARCHAR(255)
  password_hash: VARCHAR(255)
  preferred_language: ENUM('en', 'cn', 'by')
  created_at: TIMESTAMP
}

dishes }|--o{ dish_ingredients
ingredients }|--o{ dish_ingredients
dishes }|--o{ recipe_steps
dishes }|--o{ dish_categories
categories }|--o{ dish_categories
dishes }|--o{ comments
users }|--o{ comments
@enduml
```
</details>

![](Physical-Database/Physical-Database.png)






## 3. Физическая модель
### 3.1 SQL-скрипты создания таблиц

```sql
-- 创建dishes表
CREATE TABLE dishes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    name_cn VARCHAR(255),
    name_by VARCHAR(255),
    cuisine_type ENUM('Chinese', 'Belarusian') NOT NULL,
    description TEXT,
    description_cn TEXT,
    description_by TEXT,
    cooking_time INT,
    difficulty ENUM('Easy', 'Medium', 'Hard'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建ingredients表
CREATE TABLE ingredients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    name_cn VARCHAR(255),
    name_by VARCHAR(255),
    description TEXT,
    unit VARCHAR(50)
);

-- 创建dish_ingredients表
CREATE TABLE dish_ingredients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    dish_id INT,
    ingredient_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (dish_id) REFERENCES dishes(id),
    FOREIGN KEY (ingredient_id) REFERENCES ingredients(id)
);

-- 创建recipe_steps表
CREATE TABLE recipe_steps (
    id INT PRIMARY KEY AUTO_INCREMENT,
    dish_id INT,
    step_number INT,
    instruction TEXT,
    instruction_cn TEXT,
    instruction_by TEXT,
    image_url VARCHAR(255),
    FOREIGN KEY (dish_id) REFERENCES dishes(id)
);

-- 创建categories表
CREATE TABLE categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    name_cn VARCHAR(255),
    name_by VARCHAR(255),
    description TEXT
);

-- 创建dish_categories表
CREATE TABLE dish_categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    dish_id INT,
    category_id INT,
    FOREIGN KEY (dish_id) REFERENCES dishes(id),
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- 创建users表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    preferred_language ENUM('en', 'cn', 'by'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建comments表
CREATE TABLE comments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    dish_id INT,
    user_id INT,
    content TEXT,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (dish_id) REFERENCES dishes(id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```



### 3.2 Индексы и ограничения

```sql
-- Индексы для dishes
CREATE INDEX idx_dishes_name ON dishes(name);
CREATE INDEX idx_dishes_cuisine_type ON dishes(cuisine_type);

-- Индексы для ingredients
CREATE INDEX idx_ingredients_name ON ingredients(name);

-- Индексы для users
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- Индексы для comments
CREATE INDEX idx_comments_dish_id ON comments(dish_id);
CREATE INDEX idx_comments_user_id ON comments(user_id);

-- Ограничения для comments
ALTER TABLE comments
ADD CONSTRAINT chk_rating_range CHECK (rating >= 1 AND rating <= 5);

-- Ограничения для dishes
ALTER TABLE dishes
MODIFY name VARCHAR(255) NOT NULL,
MODIFY cuisine_type ENUM('Chinese', 'Belarusian') NOT NULL;

-- Ограничения для users
ALTER TABLE users
MODIFY username VARCHAR(255) NOT NULL,
MODIFY email VARCHAR(255) NOT NULL,
MODIFY password_hash VARCHAR(255) NOT NULL;
```


