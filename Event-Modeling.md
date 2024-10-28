#  Дизайн Event Modeling для китайского и белорусского кулинарного блога

## Event Modeling
Разделен на три основные части:
Пользовательский интерфейс
Информационный уровень
Поведенческий уровень


<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
  @startuml
  
  title Веб-сайт Китайской и Белорусской Кухни
  
  skinparam rectangle {
      roundCorner 25
  }
  
  rectangle "Пользовательский интерфейс" as UI {
      rectangle "Главная" as Home
      rectangle "Список блогов" as BlogList
      rectangle "Детали блога" as BlogDetail
      rectangle "Страница рецепта" as Recipe
      rectangle "Личный кабинет" as Profile
  }
  
  rectangle "Информационный уровень" as Info {
      database "Данные пользователя" as UserDB
      database "Контент блога" as BlogDB
      database "Данные рецептов" as RecipeDB
      database "Комментарии" as CommentDB
  }
  
  rectangle "Поведенческий уровень" as Behavior {
      rectangle "Регистрация" as Register
      rectangle "Вход" as Login
      rectangle "Создать блог" as CreateBlog
      rectangle "Добавить рецепт" as AddRecipe
      rectangle "Добавить комментарий" as AddComment
      rectangle "Редактировать профиль" as EditProfile
  }
  
  ' 添加连接关系
  Register --> UserDB
  Login --> UserDB
  CreateBlog --> BlogDB
  AddRecipe --> RecipeDB
  AddComment --> CommentDB
  EditProfile --> UserDB
  
  BlogList --> BlogDB
  BlogDetail --> BlogDB
  Recipe --> RecipeDB
  Profile --> UserDB
  
  @enduml
```
</details>

![](Event-Modeling/Event-Modeling.png)