## Линии

Наследует: [BaseNode](#addBaseNode)

В j2Ds есть возможность создавать объекты из линий:

    var pos = vec2df(50, 50), // Позиция
        scale = 1,            // Фактор увеличения масштаба. > 1 увеличение, < 1 уменьшение
        width = 2,            // Толщина линий
        color = 'black',      // Цвет линии
        flagFill = true,      // Флаг (true/false) заливки объекта
        colorFill = 'red';    // Если указан флаг заливки, можно назначить цвет

    var points = [];          // Массив массивов точек

    points = [ [0, 0], [10, 10], [20, 0], [10, -10], [0, 0] ];

    var a = scene.addLineNode(pos, points, scale, color, width, flagFill, colorFill); 


Для отрисовки объекта так же используется методв draw():

    a.draw();
