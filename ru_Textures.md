## Шаблоны текстурирования

В j2Ds вы можете вместо загрузки ткстуры из файла создавать ее "на лету" командой createImageMap, или же закрасить слой по шаблону
командой onContext, которые принимают лишь один аргумент - это контекст для отрисовки. Внутри этих функций вы можете использовать шаблоны 
текстурирования.

Начинается любой шаблон командой textureManager.templates.названиеШаблона, где "названиеШаблона" - это функция текстурирования:

* textureManager.templates.ellips(context, vec2df(width, height), color) - Рисует эллипс
* textureManager.templates.fillRect(context, vec2df(width, height), color) - Рисует прямоугольник закрашенный
* textureManager.templates.strokeRect(context, vec2df(width, height), color, lineWidth) - Рисует пустой прямоугольник
* textureManager.templates.gradientL(context, vec2df(width, height), colors [, izHorizontal]) - Рисует линейный градиент, colors - массив цветов
* textureManager.templates.gradientR(context, vec2df(width, height), vec2df(x1, y1), r1, vec2df(x2, y2), r2, colors) - Рисует радиальный градиент, colors - массив цветов


