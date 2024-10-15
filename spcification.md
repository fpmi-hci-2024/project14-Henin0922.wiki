<!-- ![Food Lover](https://www.plantuml.com/plantuml/png/PO_1pe9038JlVOg6EuSVxd-899uy68qFq2m5DbcewHOz6DzTM8qXU6fc-cNQgQAHsZG42DmQcg3whZTilB8pBoEGCr7CzY8D7kJ6cY55R6UP52mSZLrWN91Z86j51tm0uXJPKMJCTYhtUPxO-Il7572f_zP4hKos9OerSUv9tpS-snAUy7q3y_m_PMwTuiSfeUAncIk_0000) -->

# Спецификация проекта блоа о культуре Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде 'Use Case' диаграммы и сценария одного из вариантов испльзования.

<details> 
  <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
left to right direction
actor "biogger" as bl
actor "viewer" as vw 

rectangle Blog{
usecase "View Article" as UC1
usecase "Posting Article" as UC2
usecase "Create Article" as UC3
usecase "Edit Article" as UC4
usecase "Delete Article" as UC5
usecase "Publish Article" as UC6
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

### Сценарий "Добавить статью"