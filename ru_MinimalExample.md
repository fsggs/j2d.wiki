## Минимальный игровой код

Чтобы подготовить страницу для организации игрового приложения, необходимо наличие обязательных элементов:

1. Скрипт движка
1. [Функция инициализации сцены](#scene)
1. Функция, описывающая [игровое состояние](#gameState)

Код ниже представляет минимально необходимый код:
```html
<!DOCTYPE html>
<html> 
 <head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta name="viewport" content="width=device-width,user-scalable=no" />
  <script type="text/javascript" src="j2ds/j2ds.js"></script>
  <title>Пример игрового кода</title>
 </head>
 <body>

<script type="text/javascript">

// Объект сцены для быстрого доступа
var scene = j2ds.getScene();

// вектор для быстрого доступа
var vec2di = j2ds.vector.vec2di;

// инициализация сцены
scene.init(640, 480);

// Игровое состояние Game
var Game = function () {
 // Очищаем сцену
 scene.clear(); 
 
 /* Вся игровая логика происходит тут */
 
};

// После описания игрового состояния, оно не будет выполняться, пока игра не будет запущена.
// Для этого используется команда start:
scene.start(Game, 30); // Второй параметр - FPS
</script>

 </body>
</html>
```