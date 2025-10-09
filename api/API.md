## API документація
## Reviews
- [OpenAPI файл](/api/openapi.yaml)
- Приклад Swagger:
  ![Swagger Screenshot](/api/reviews.png)

### Ендпоїнти
| Метод | Шлях | Опис |
|--------|------|------|
| POST | /reviews | Створити новий відгук |
| GET | /reviews | Отримати всі відгуки |
| GET | /reviews/{id} | Деталі відгуку |
| PUT | /reviews/{id} | Оновити відгук |
| DELETE | /reviews/{id} | Видалити відгук |
| GET | /health | Перевірка стану API |