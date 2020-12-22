# Отчет о лабораторных работах # 
# Студента группы [ИДБ-17-06](https://github.com/stankin/design-part-1/wiki/list-idb-17-06) Никитина Георгия
##  Лабораторная работа 1 ## 
Студент пишет книгу
![Студент пишет книгу](https://github.com/vivatgeorge/nikitin/blob/main/Lab1/Screenshot_1.png)
@startuml
skinparam actor {
	BackgroundColor White
	A rrowColor Black
	BorderColor Black
}
skinparam usecase {
	BackgroundColor White
	ArrowColor Black
	BorderColor Black
}
left to right direction
actor P0 as "Человек"
actor M0 as "Модуль"
actor P as "Студент"
actor M as "Блокнот"
usecase A as "Писать"
P -- (A)
(A) -- M
P0 <|-- P
M --|> M0
@enduml