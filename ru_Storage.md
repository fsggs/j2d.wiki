## Локальное хранилище

Для хранения информации есть соответствующий объект:

    var myLocal = j2ds.createLocal('test');

, где 'test' - это уникальнй id для экземпляра хранилища. Уникальный инденификатор нужен 
для того, чтобы хранить идентичные поля.

Для сохранения информации:

    myLocal.save('myName', 'Skaner');

Для сохранения ноды/объекта:

    myLocal.saveNode('myNode', idOfNode);

, где idOfNode - объект или нода.

Для проверки существования переменной в хранилище:

    myLocal.is('myName'); // true/false

Для загрузки переменной:

    myLocal.load('myName'); // Skaner

Для загрузки объекта:

    myLocal.loadNode('myNode'); // Object "idOfNode"