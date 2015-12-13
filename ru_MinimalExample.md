## Минимальный игровой код

Перед тем как начать писать свое первое приложение нужно определить архитектуру вашего будущего приложения, в отличии от оригинальной библиотеки плагин позволяет писать игру модульно, используя архитектуру AMD. Давайте посмотрим на главные отличия объявления вашего приложения:

**Как AMD модуль:**
 - index.html 

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>My first application</title>
    <link rel="stylesheet" href="style.css" type="text/css"/>
    <link rel="stylesheet" href="css/jquery.j2d.min.css" type="text/css"/>
</head>
<body>

<div id="j2d" class="2d-application canvas pause-disable"></div>

<script src="vendor/require.min.js" data-main="application" type="application/javascript"></script>
</body>
</html>
```
>Для загрузки мы используем require.js, при подключении его в html мы указываем аттрибут data-main отвечающий за название скрипта приложения, мы указали application, поэтому буде загружен application.js  

  - application.js

```javascript

// Настраиваем require.js для работы с нашим плагином
requirejs.config({
    baseUrl: "js/", // Путь где лежат все библиотеки
    paths: {
        'jquery': '../vendor/jquery.min' // Указываем путь к jQuery
    },
    bundles: { 
        // Указываем какие пакеты содержит наш бандл
        'jquery.j2d.all.min': [
            'jquery.j2d',
            'j2d.frame',
            'j2d.scene',
            'j2d.layers',
            'j2d.base',
            'j2d.circle',
            'j2d.fps',
            'j2d.input',
            'j2d.io.legacy',
            'j2d.line',
            'j2d.rect',
            'j2d.sprite',
            'j2d.text',
            'j2d.textures',
            'j2d.storage',
            'j2d.webGL2d',

            'vanilla.override'
        ]
    }
});

// Объявляем модуль и его зависимости
define('Application', [
    'jquery',
    'jquery.j2d'
], function ($, J2D) {
    "use strict";

    // Активируем плагин на странице
    J2D.initJQueryPlugin();

    $(document).ready(function () {
		// Ваш игровой код
    });
});

// Загружаем модуль
require(['Application']);
```


**Как глобальный скрипт:**
  
  - index.html

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>My first application</title>
    <link rel="stylesheet" href="style.css" type="text/css"/>
    <link rel="stylesheet" href="../../src/css/jquery.j2d.css" type="text/css"/>
</head>
<body>

<div id="j2d" class="2d-application canvas pause-disable"></div>

<script src="vendor/jquery.min.js" type="application/javascript"></script>
<script src="js/jquery.j2d.all.min.js" type="application/javascript"></script>
<script src="application.js" type="application/javascript"></script>
</body>
</html>
```

- application.js

```javascript
(function () {
    "use strict";

    // Активируем плагин на странице
    J2D.initJQueryPlugin();

    $(document).ready(function () {
         // Ваш игровой код
    });
})();
```

---

**Игровой код:**

Код ниже представляет минимально необходимый игровой код:
```javascript

// Объект игрового движка
var j2d = $('#j2d').j2d();

// Объект сцены для быстрого доступа
var scene = j2d.scene;

// вектор для быстрого доступа
var vec2df = j2d.vector.vec2df;
var vec2di = j2ds.vector.vec2di;

// Инициализация сцены
scene.init(400, 300);

// Функция управления
var move_controller = function () {
};

// Функция отрисовки
var draw_viewport = function (data) {
    // Очищаем сцену
    scene.clear();
    
    /* Вся игровая логика происходит тут */
};

// Главная игровая функция|игровое состояние
var Game = function (timestamp, data) {
    scene.async(draw_viewport);
    scene.async(move_controller);
};

// После описания игрового состояния, оно не будет выполняться, пока игра не будет запущена.
// Для этого используется команда start
scene.start(Game, 60);  // Второй параметр - FPS
```