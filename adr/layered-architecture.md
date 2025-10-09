# 🧱 Архітектура проєкту MAINCODE

## 📂 Структура директорій

```plaintext
MAINCODE/
├── backend/
│   ├── api/
│   │   └── productController.js     
│   ├── domain/
│   │   └── product.js               
│   ├── service/
│   │   └── productService.js         
│   ├── uploads/                      
│   │   └── *.jpg / *.png
│   ├── database/
│   │   └── music_store.sql          
│   ├── .gitignore
│   ├── index.js                     
│   └── package.json / package-lock.json
│
├── frontend/
│   ├── public/
│   │   └── icon.png
│   ├── src/
│   │   ├── components/
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── ProductCard.jsx
│   │   │   ├── ProductDetails.jsx
│   │   │   ├── ReviewForm.jsx
│   │   │   └── ReviewList.jsx
│   │   ├── data/
│   │   │   └── models.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   ├── main.jsx
│   │   └── *.jsx (Home, Cassettes, Vinyls)
│   ├── index.html
│   ├── vite.config.js
│   ├── .gitignore
│   └── package.json / package-lock.json
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json / package-lock.json
└── README.md
```
## Напрямок Залежностей
Залежності в архітектурі, подібній до цієї, зазвичай протікають зверху вниз, від менш стабільних/специфічних модулів до більш стабільних/загальних.

1. Фронтенд (Frontend) - Бекенд (Backend)
Фронтенд (frontend/src/*) залежить від Бекенду (backend/*) для отримання, створення, оновлення та видалення даних.

Напрямок: Компоненти (ProductDetails.jsx, ReviewForm.jsx, Home.jsx, *.jsx) → API Ендпоінти (backend/api/productController.js).

Механізм: HTTP-запити (GET, POST, PUT, DELETE) через fetch або бібліотеки типу axios.

2. Бекенд Внутрішні Залежності
Контролери залежать від Сервісів.

Напрямок: productController.js → productService.js.

Роль: Контролер обробляє запит і делегує бізнес-логіку Сервісу.

Сервіси залежать від Моделей/Домену та Бази Даних.

Напрямок: productService.js → product.js (модель/сущність) та database/music_store.sql (або ORM/DB-клієнт).

Роль: Сервіс використовує Модель для визначення структури даних і взаємодіє з Базою Даних для операцій.

Сервіси/Контролери можуть залежати від Статичних Файлів (Uploads).

Напрямок: productService.js або productController.js → uploads/.

Роль: Для читання, запису чи повернення посилань на зображення.

3. Фронтенд Внутрішні Залежності
Сторінки/Маршрути залежать від Компонентів та Даних.

Напрямок: Home.jsx, Cassettes.jsx, Vinyls.jsx → components/*, data/models.js.

Роль: Сторінки використовують компоненти для побудови інтерфейсу та локальні дані/моделі для структури.

Компоненти високого рівня залежать від Компонентів низького рівня.

Напрямок: ProductDetails.jsx → ReviewList.jsx, ReviewForm.jsx.

Роль: Складені компоненти використовують простіші для своєї роботи.

## Заборонені Зв'язки
1.Бекенд - Фронтенд (Горизонтальна заборона)

Заборонено: Жоден файл у backend/ не повинен імпортувати або напряму залежати від коду у frontend/src/.

Причина: Бекенд має бути незалежним від способу відображення даних. Це порушує розділення шарів.

2.Шари Бекенду (Порушення чистих архітектур)

Заборонено: productController.js (найвищий рівень) не повинен безпосередньо взаємодіяти з Базою Даних (music_store.sql / ORM). Ця логіка повинна бути інкапсульована у productService.js.

Заборонено: product.js (Модель/Домен) не повинен імпортувати або залежати від логіки productController.js або productService.js. Модель має бути незалежною (Core/Domain).

3.Прямий доступ до файлів (Фронтенд)

Заборонено: Фронтенд-компоненти (frontend/src/*) не повинні напряму звертатися до внутрішніх файлів бекенду, наприклад, backend/database/music_store.sql або backend/index.js.

Причина: Взаємодія має відбуватися лише через публічні API-ендпоінти бекенду.