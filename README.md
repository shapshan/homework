# Spring Boot CRUD (Product)

Стек: Java 17, Spring Boot 3, Spring Web, Spring Data JPA, H2, Validation.

## Запуск
    mvn spring-boot:run

## Эндпоинты
| Метод  | URL                  | Описание          |
|--------|----------------------|-------------------|
| GET    | /api/products        | список            |
| GET    | /api/products/{id}   | один продукт      |
| POST   | /api/products        | создать           |
| PUT    | /api/products/{id}   | обновить          |
| DELETE | /api/products/{id}   | удалить           |

## Примеры
    curl -X POST localhost:8080/api/products -H "Content-Type: application/json" \
      -d '{"name":"Laptop","description":"15 inch","price":1200.50,"quantity":5}'
    curl localhost:8080/api/products
    curl -X PUT localhost:8080/api/products/1 -H "Content-Type: application/json" \
      -d '{"name":"Laptop Pro","description":"16 inch","price":1500,"quantity":3}'
    curl -X DELETE localhost:8080/api/products/1

Веб-интерфейс: http://localhost:8080/

H2 консоль: http://localhost:8080/h2-console  (JDBC URL: jdbc:h2:mem:cruddb, user: sa)
