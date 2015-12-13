## Шаблоны текстурирования

В j2D вы можете вместо загрузки текстуры из файла создавать ее "на лету" методом createImageMap, или же закрасить слой по шаблону методом onContext, которые принимают лишь один аргумент - это контекст для отрисовки. Внутри этих методов вы можете использовать шаблоны текстурирования.

Начинается любой шаблон командой textureManager.templates.названиеШаблона, где "названиеШаблона" - это функция текстурирования:

|Method textureManager.templates|Описание|
|---|---|
|ellipsis(context, vec2df(width, height), color) | Рисует эллипс|
|fillRect(context, vec2df(width, height), color) | Рисует прямоугольник закрашенный|
|strokeRect(context, vec2df(width, height), color, lineWidth) | Рисует пустой прямоугольник|
|gradientL(context, vec2df(width, height), colors [, izHorizontal]) | Рисует линейный градиент, colors - массив цветов|
|gradientR(context, vec2df(width, height), vec2df(x1, y1), r1, vec2df(x2, y2), r2, colors)| Рисует радиальный градиент, colors - массив цветов|


