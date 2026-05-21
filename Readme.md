# Animated SVG Border

Небольшой HTML/CSS-пример анимированной SVG-обводки, которую можно вставлять внутрь разных элементов: карточек, кнопок, баннеров, блоков с картинкой и т.д.

Обводка строится через `svg > rect` поверх контейнера. Видимый штрих бегает по периметру за счёт `stroke-dasharray`, `stroke-dashoffset`, `pathLength="100"` и CSS-анимации.

## Как использовать

Минимальная разметка:

```html
<div
  class="ab"
  data-ab-radius="24"
  data-ab-arc="18"
  data-ab-stroke-width="3"
  data-ab-duration="2.5"
>
  <svg class="ab__svg" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <rect class="path" pathLength="100" />
  </svg>

  <div class="ab__content">
    Контент блока
  </div>
</div>
```

Размеры, фон и раскладку задавай самому контейнеру `.ab` или его модификаторам:

```css
.my-card {
  width: 320px;
  min-height: 160px;
  background: #111827;
  color: #fff;
}
```

```html
<div class="ab my-card" data-ab-radius="20" data-ab-arc="24" data-ab-duration="4">
  <svg class="ab__svg" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <rect class="path" pathLength="100" />
  </svg>
  <div class="ab__content">...</div>
</div>
```

## Параметры

Все `data-*` значения передаются числами без единиц:

- `data-ab-radius="24"` — радиус в `px`.
- `data-ab-arc="18"` — длина видимой части штриха в условных единицах `pathLength="100"`.
- `data-ab-stroke-width="3"` — толщина линии в `px`.
- `data-ab-duration="2.5"` — время одного оборота в секундах.

Примеры:

```html
<!-- Быстро, короткий штрих -->
<div class="ab" data-ab-radius="999" data-ab-arc="8" data-ab-stroke-width="2" data-ab-duration="1.2">
  ...
</div>

<!-- Медленно, длинный штрих -->
<div class="ab" data-ab-radius="24" data-ab-arc="30" data-ab-stroke-width="4" data-ab-duration="10">
  ...
</div>
```

## Цвет и градиент

Обычный цвет задаётся через CSS-переменную:

```css
.my-card {
  --ab-stroke: #7cffb6;
}
```

Для градиента можно использовать `stroke: url(#gradientId)`. В демо есть модификаторы:

- `ab--stroke-linear` — линейный градиент.
- `ab--stroke-radial` — радиальный градиент.
- `ab--stroke-paint` — свой paint server через `--ab-stroke-paint`.

Пример:

```html
<div class="ab ab--stroke-linear" data-ab-radius="20" data-ab-arc="24" data-ab-duration="3">
  <svg class="ab__svg" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <rect class="path" pathLength="100" />
  </svg>
  <div class="ab__content">Градиентная обводка</div>
</div>
```

Важно: SVG-градиент привязан к области (`bbox` / координатам), а не к длине бегущего штриха. Поэтому при анимации цвет может меняться неравномерно. Стабильный градиент именно вдоль короткой бегущей дуги в этой SVG-схеме нативно не выражается.

## Важные детали

- `pathLength="100"` на `rect` обязателен: так длина периметра нормализуется до `100`, и `data-ab-arc` работает одинаково для разных размеров.
- `data-ab-radius`, `data-ab-stroke-width` и `data-ab-duration` передаются числами без `px` / `s`, потому что typed `attr(..., length|time)` поддерживается нестабильно.
- Для полной «таблетки» используй большое значение радиуса, например `data-ab-radius="999"`.
- Контент должен лежать внутри `.ab__content`, чтобы SVG-обводка оставалась декоративным слоем поверх блока.
- Для изображения внутри блока можно использовать `object-fit: cover` и `border-radius: inherit`.

## Файлы

- `index.html` — примеры разных блоков.
- `style.css` — вся логика анимированной SVG-обводки и стили демо.
