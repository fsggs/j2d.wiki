## Спрайт-карта


В j2Ds есть возможность использовать спрайты, как объекты, взаимодействующие с игровым миром, но для их создания
требуется специально подготовленной изображение - спрайт-карта.
> Пример спрайт-карты: ![sptiteMap](http://spritedatabase.net/files/mobile/1356/Sprite/PS-OfficerNiao.png)

Формат такой спрайт-карты имеет только одно обязательное условия: *кадры должны располагаться горизонтально!*

j2Ds позволяет вам загружать такие спрайт карты через объект j2ds.getTextureManager().

Для загрузки спрайт-карты есть специальная команда:

    var textureManager = j2ds.getTextureManager();

    var imageMap = textureManager.loadImageMap('my_folder/my_image.png');

Этой командой изображение станет доступным для обработки внутри движка.


Кроме того, вы можете низкоуровневым способом создавать свои собственные спрайт-карты средствами движка. Для этого есть команда:

    var width = 400,
        height = 100;
    
    var createImg = function(context) {
     for (var i = 0; i < 400; i+=100) {
      context.fillStyle = j2ds.math.rndColor(100, 250, 1);
      context.fillRect(i, 0, i+100, 100);
     }
    }

    var imageMap = textureManager.createImageMap(width, height, createImg);


Ну или же передать все параметры непосредственно в функцию:


    var imageMap = textureManager.createImageMap(400, 100, function(context) {
     for (var i = 0; i < 400; i+=100) {
      context.fillStyle = j2ds.math.rndColor(100, 250, 1);
      context.fillRect(i, 0, i+100, 100);
     }
    });

Функция "конструктор" для текстуры принимает лишь один параметр - ссылку на контекст новой текстуры и сама же его воссоздает.


Но сам по себе объект imageMap ни с чем не может взаимодействовать, это просто подготовленный объект для взятия из него
необходимых спрайтов или анимаций. Чтобы "извлечь" анимацию или картинку из него, есть команда:

<a name="addSpriteNode-anim"></a>

    var sourceX = 0,    // Позиция первого кадра по X
        sourceY = 0,    // Позиция первого кадра по Y
        sourceH = 60,   // Высота первого кадра
        sourceW = 30;   // Ширина первого кадра
        frameCount = 1; // Количеество кадров, если это анимация
    
    // Создание анимации
    var anim = imageMap.getAnimation(sourceX, sourceY, sourceW, sourceH, frameCount);

> Примечание: Теперь такую анимацию можно передать в качестве аргумента для вывода на слой/сцену.
> Примечание № 2: sourceX,Y,W,H не должны выходить за пределы изображения

