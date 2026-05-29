# CSS Weather Forecast

Навчальний фронтенд-проєкт з верстки блоку прогнозу погоди.

## Опис

У цьому проєкті зверстано макет **CSS Weather Forecast**.
Міста оформлені як список, а розміщення блоків виконано за допомогою `display: inline-block`.

## Що зроблено

* Міста реалізовані як список `ul/li`
* Для розміщення блоків використано `display: inline-block`
* Не використовувались `float`, `flex`, `grid`
* Ширина блоків задана у відсотках
* Додано hover-ефект зі зміною прозорості через `opacity`
* Підключено Weather Icons

## Структура проєкту

```text
weather-forecast/
├── index.html
├── style.css
├── README.md
├── css/
│   └── weather-icons.css
└── font/
    ├── weathericons-regular-webfont.eot
    ├── weathericons-regular-webfont.svg
    ├── weathericons-regular-webfont.ttf
    ├── weathericons-regular-webfont.woff
    └── weathericons-regular-webfont.woff2
```

## Особливості реалізації

Основна сітка міст побудована без використання flexbox, grid або float.
Кожен елемент списку має `display: inline-block`, а ширина задається класами:

* `city-small` — 25%
* `city-medium` — 50%
* `city-large` — 100%

Для прибирання проміжків між `inline-block` елементами батьківському списку задано `font-size: 0`, а самим містам повернуто потрібний розмір шрифту.

