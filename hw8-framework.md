# Решение домашнего задания Архитектура

Реализация фреймворка (я бы лучше называл ее библиотекой) на базе flux архитектуры находится в папке drowsy.<br>
Для компиляции библиотеки используйте команду <code>npm run build</code>

Для примера drowsy был внедрен в учебный проект на страницу с событиями, для отслеживания положения камеры (компонент additional__cam).<br>
Для просмотра примера используйте команду <code>tars dev</code><br>
пример находится на станице http://localhost:3004/events.html
****
# Документация drowsy
 Используйте drowsy в качестве синглтона на странице.<br>
![](https://pp.userapi.com/c844616/v844616254/12d7f8/MZtX1HE8Giw.jpg)

### Quick start
* Инциализация <br>
```
import { Drowsy } from 'static/js/libraries/drowsy';
const flux = new Drowsy();
```
* Подключение компонента к drowsy<br>
```
import { View } from 'static/js/libraries/drowsy/View';
class NewView extends View {...}
const newView  = new NewView()
flux.addView('newView-Name', newView);
```
* Регистрация событий компонента<br>
```
flux.addActionToView('ActionType-Name', 'newView-Name');
```
* Регистрация функции обратного вызыва, который произойдет при возникновении события<br>
```
const callback = (stateArgs) => {flux.store.setState('State-Name', stateArgs);}
flux.registrateCallback('Callback-name', callback, 'ActionType-Name');
```
* Регистрация подписки компонентов на изменения событий <br>
```
flux.store.subscribe('newView-Name', 'State-Name');
```
* Перерисовка компонента<br>
Необходимо в дочернем классе View (NewView) переопределить метод update(data).
```
update(data) {
        switch (data[0].stateName) {
            case 'State-Name':
                changeElementTransform(this.el, data[0].stateData.someData);
                break;
            default:
                break;
        }
    }
```
* Триггер события <br>
```
const someData = getSomeData();
flux.doAction('ActionType-Name', 'newView-Name', { someData });
```


***

P.S.
Если читаете это сообщение - то я вырубился спать и не успел покрыть тестами.