## Слои (Layers)

Для оптимизации производительности и снижения затрат на отрисовку статических объектов j2D поддерживает возможность создания и обработки слоев.

```javascript
var scene = j2d.getScene();
var layers = j2d.getLayers();
```

### Сцена, как слой

Объект scene является центральным слоем. Для доступа к слою сцены есть метод:
```javascript
scene.getLayer().метод()
```

Либо 
```javascript
layers.layer('sceneNode').метод()
```

В качестве метода можно использовать все стандартные функции для слоев.

Новые слои можно добавлять как поверх сцены, так и позади.
Для определения глубины слоя используется индекс позиции:
```javascript
// Создание слоя с именем background и индексом позиции '-1',
// Что означает, что слой будет располагаться позади основного слоя
// на -1 уровень
layers.add('background', -1);
```

Для того, чтобы расположить слой спереди, достаточно указать положительный индекс позиции.

### Доступ к слою

Для доступа к слою и его методам и свойствам используется команда:
```javascript
layers.layer('background').метод();
```

Либо можно завести переменную для быстрого доступа при создании слоя:

```javascript
var myLayer = layers.add('background', -1);
```

И затем доступ можно осуществлять как первым методом, так и:
```javascript
myLayer.метод()
```

### Заливка слоя

Для заливки слоя одним цветом:
```javascript
layers.layer('background').fill('blue');
```

### Скрыть/показать слой

Если слой необходимо скрыть или показать:
```javascript
layers.layer('background').setVisible(true/false);
```

### Прозрачность слоя

Для задания прозрачности слою есть команда:
```javascript
setAlpha(0.5);
```

Чтобы получить прозрачность:
```javascript
getAlpha()
```

### Перемещение слоя

Так же слой можно перемещать вперед и назад:
```javascript
var index = 1; // переместить слой спереди сцены на 1 уровень
layers.layer('background').setIndex(index); 
```
### Методы рисования

Для слоев так же актуальны следующие методы:
```javascript
layers.layer('background')
    .clear()
    .clearNode(idNode)
    .clearRect(pos, size);
```

Вы так же всегда имеете доступ к контексту слоя посредством функции onContext:
```javascript
layers.layer('background').onContext(function(context) {
    context.fillStyle = 'black';
    context.fillRect(0, 0, 25, 25); // нарисует черный квадрат
});
```

Пример заливки слоя градиентом:
```javascript
layers.add('back', -1);
layers.layer('back').onContext(function (context) {
    textureManager.templates.gradientL(
        context, 
        vec2df(scene.width, scene.height),
        ['black', 'rgba(0,0,0,0)', 'black']
    );
});
```

> Примечание: textureManager.templates.gradientL() - это функция
из набора [Шаблонов](ru_Textures) создания текстур.


### Удаление слоя

Если требуется удалить слой:
```javascript
layers.layer('background').destroy();
```

> Примечание: дважды добавить слой с одним и тем же именем невозможно.
