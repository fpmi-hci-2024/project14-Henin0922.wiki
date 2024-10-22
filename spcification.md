<!-- ![Food Lover](https://www.plantuml.com/plantuml/png/PO_1pe9038JlVOg6EuSVxd-899uy68qFq2m5DbcewHOz6DzTM8qXU6fc-cNQgQAHsZG42DmQcg3whZTilB8pBoEGCr7CzY8D7kJ6cY55R6UP52mSZLrWN91Z86j51tm0uXJPKMJCTYhtUPxO-Il7572f_zP4hKos9OerSUv9tpS-snAUy7q3y_m_PMwTuiSfeUAncIk_0000) -->

# Спецификация проекта блога о китайской и белорусской кухне

## Функциональные требования

Функциональные требования представлены в виде ‘Use Case’ диаграммы и сценария одного из вариантов использования.

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
left to right direction
actor "blogger" as bl
actor "viewer" as vw 

rectangle Blog{
usecase "View Recipe" as UC1
usecase "Posting Recipe" as UC2
usecase "Create Recipe" as UC3
usecase "Edit Recipe" as UC4
usecase "Delete Recipe" as UC5
usecase "Publish Recipe" as UC6
}

 bl --> UC1
 bl --> UC2

 vw --> UC2

 UC2 <|-- UC3
 UC2 <|-- UC4
 UC2 <|-- UC5
 UC2 <|-- UC6
@enduml
```
</details>

![](spcification/spcification.png)






## Диаграмма активности

Теперь создадим диаграмму активности, описывающую процесс публикации новой статьи:

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
start
:Администратор входит в систему;
:Выбирает "Опубликовать новую статью";
:Вводит заголовок статьи;
:Выбирает категорию кухни (белорусская/китайская);
:Пишет содержание статьи;
:Загружает фотографии блюд;
:Добавляет теги;
:Предварительный просмотр статьи;
if (Доволен содержанием?) then (да)
  :Публикует статью;
  :Система уведомляет подписчиков;
else (нет)
  :Редактирует статью;
endif
stop
@enduml
```
</details>

![](spcification/spcification-1.png)





## Диаграмма классов

Создайте диаграмму классов, описывающую основные классы системы блога:

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
class User {
  -id: int
  -username: string
  -email: string
  -password: string
  +register()
  +login()
  +postComment()
}

class Article {
  -id: int
  -title: string
  -content: text
  -author: User
  -category: string
  -tags: List<string>
  -createdAt: datetime
  +publish()
  +edit()
  +delete()
}

class Comment {
  -id: int
  -content: text
  -author: User
  -article: Article
  -createdAt: datetime
  +post()
  +edit()
  +delete()
}

class Category {
  -id: int
  -name: string
  +addArticle()
  +removeArticle()
}

User "1" -- "*" Article: writes
User "1" -- "*" Comment: posts
Article "1" -- "*" Comment: has
Article "*" -- "1" Category: belongs to

@enduml
```
</details>

![](spcification/spcification-2.png)





## Диаграмма последовательности

Создайте диаграмму последовательности, описывающую процесс поиска и чтения пользователем статьи:

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
actor Пользователь
participant "Веб-интерфейс" as UI
participant "Поисковый движок" as SE
participant "Репозиторий статей" as AR
participant "База данных" as DB

Пользователь -> UI: Вводит ключевые слова для поиска
UI -> SE: Отправляет запрос на поиск
SE -> DB: Запрашивает соответствующие статьи
DB --> SE: Возвращает совпадения
SE --> UI: Отображает результаты поиска
Пользователь -> UI: Выбирает статью
UI -> AR: Запрашивает содержание статьи
AR -> DB: Получает данные статьи
DB --> AR: Возвращает данные статьи
AR --> UI: Отображает содержание статьи
Пользователь -> UI: Читает статью

@enduml
```
</details>

![](spcification/spcification-3.png)







## Диаграмма компонентов

Создайте диаграмму компонентов, описывающую основные компоненты системы ведения блога:

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
package "Система блога о еде" {
  [Фронтенд] as FE
  [Управление пользователями] as UM
  [Управление статьями] as AM
  [Поисковый движок] as SE
  [Система комментариев] as CS
  [База данных] as DB
}

FE ..> UM : использует
FE ..> AM : использует
FE ..> SE : использует
FE ..> CS : использует
UM ..> DB : чтение/запись
AM ..> DB : чтение/запись
SE ..> DB : чтение
CS ..> DB : чтение/запись

@enduml

```
</details>

![](spcification/spcification-4.png)







### Сценарий "Добавить статью"