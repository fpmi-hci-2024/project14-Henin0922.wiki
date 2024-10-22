#  Спецификация сайта китайской и белорусской гастрономии EventStorming

## EventStorming

На этой диаграмме EventStorming показана конструкция нашей системы, включающая три уровня: общая картина, моделирование процессов и разработка программного обеспечения.

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!define EVENTCOLOR LightYellow
!define COMMANDCOLOR LightBlue
!define AGGREGATECOLOR LightGreen
!define POLICYCOLOR LightGray

skinparam roundcorner 10
skinparam shadowing false
skinparam ArrowColor Black
skinparam ArrowThickness 1
skinparam DefaultTextAlignment center

' Большая картина (Big Picture)
title Китайская и белорусская кухня - EventStorming Большая картина

rectangle "Пользователь\nзарегистрирован" as user_registered #EVENTCOLOR
rectangle "Рецепт\nдобавлен" as recipe_added #EVENTCOLOR
rectangle "Рецепт\nпросмотрен" as recipe_viewed #EVENTCOLOR
rectangle "Комментарий\nопубликован" as comment_posted #EVENTCOLOR
rectangle "Блог\nопубликован" as blog_published #EVENTCOLOR
rectangle "Рассылка\nотправлена" as newsletter_sent #EVENTCOLOR

rectangle "Зарегистрировать\nпользователя" as register_user #COMMANDCOLOR
rectangle "Добавить\nрецепт" as add_recipe #COMMANDCOLOR
rectangle "Просмотреть\nрецепт" as view_recipe #COMMANDCOLOR
rectangle "Опубликовать\nкомментарий" as post_comment #COMMANDCOLOR
rectangle "Опубликовать\nблог" as publish_blog #COMMANDCOLOR
rectangle "Отправить\nрассылку" as send_newsletter #COMMANDCOLOR

rectangle "Пользователь" as user #AGGREGATECOLOR
rectangle "Рецепт" as recipe #AGGREGATECOLOR
rectangle "Комментарий" as comment #AGGREGATECOLOR
rectangle "Блог" as blog #AGGREGATECOLOR
rectangle "Рассылка" as newsletter #AGGREGATECOLOR

rectangle "Отправка\nуведомлений" as email_notification #POLICYCOLOR
rectangle "Модерация\nконтента" as content_moderation #POLICYCOLOR

' Моделирование процесса (Process Modeling)
title Процесс добавления рецепта

actor "Пользователь" as actor
rectangle "Начать добавление\nрецепта" as start_add_recipe #COMMANDCOLOR
rectangle "Черновик рецепта\nсоздан" as recipe_draft_created #EVENTCOLOR
rectangle "Редактировать\nрецепт" as edit_recipe #COMMANDCOLOR
rectangle "Рецепт\nотредактирован" as recipe_edited #EVENTCOLOR
rectangle "Отправить на\nпроверку" as submit_for_review #COMMANDCOLOR
rectangle "Рецепт отправлен\nна проверку" as recipe_submitted #EVENTCOLOR
rectangle "Проверить\nрецепт" as review_recipe #COMMANDCOLOR
rectangle "Рецепт\nодобрен" as recipe_approved #EVENTCOLOR
rectangle "Опубликовать\nрецепт" as publish_recipe #COMMANDCOLOR
rectangle "Рецепт\nопубликован" as recipe_published #EVENTCOLOR

actor --> start_add_recipe
start_add_recipe --> recipe_draft_created
recipe_draft_created --> edit_recipe
edit_recipe --> recipe_edited
recipe_edited --> submit_for_review
submit_for_review --> recipe_submitted
recipe_submitted --> review_recipe
review_recipe --> recipe_approved
recipe_approved --> publish_recipe
publish_recipe --> recipe_published

' Проектирование программного обеспечения (Software Design)
title Проектирование программного обеспечения

component "Сервис\nпользователей" as user_service
component "Сервис\nрецептов" as recipe_service
component "Сервис\nкомментариев" as comment_service
component "Сервис\nблогов" as blog_service
component "Сервис\nуведомлений" as notification_service
component "Сервис\nмодерации" as moderation_service

user_service --> recipe_service
recipe_service --> comment_service
user_service --> blog_service
user_service --> notification_service
recipe_service --> notification_service
blog_service --> notification_service
recipe_service --> moderation_service
comment_service --> moderation_service
blog_service --> moderation_service

@enduml
```
</details>

![](EventStorming-Specification\EventStorming-Specification.png)