# Решение третье домашнего задания ШРИ2018 / Мультимедиа

Общее:<br>
Для локального запуска вам потребуется установить tars-cli
<br>Клиентская часть находится в папке client<br>
Исходники находятся в папке markup.<br>
Для локального запуска используйте команду <code>tars dev</code> <br>
gp - https://selnapenek.github.io/shi-hm1-responsove-desing/cctv.html<br>

<br>На macOS tars установился с 6 версии node(если точнее то с 6.14.4; npm v3.10.10), на windows с 8.<br>
<br>Использую tars как еще одну абстракцию над webpack и gulp, из коробки все необходимое для комфортной работы.<br>
<br>markup/components/cctv - основные файлы для реализации этого задания.<br>
<br>Из-за CORS ошибки сбивается видео, не знаю что с этим делать, надеюсь вы с такой проблемой не столкнетесь.<br>

<br>https://github.com/mad-gooze/shri-2018-2-multimedia-homework/blob/master/streams/README.md - тестовые потоки.<br>

<br>Анимацию разворачивания в fullscreen реализовал css анимацией.<br>
Проигрывание видео в fullscreen - через canvas который дублирует исходное видео.<br>
Яркость и Контраст при помощи css фильторв.<br>
Для визуализации аудио использовал d3.<br>

<br>При непрерывных видеопотоках просадки по fps не замечалось.
<br>Если масштабировать - то canvas+requestAnimationFrame стоит заменить на WebGL/Three.js,<br>
css фильтры в принципе и так гибкие, но если понадобится больше контроля - WebGL,<br>
d3 можно заменить на webanimation api.<br>
<br>
pullrequest до всех правок - https://github.com/Selnapenek/shi-hm1-responsove-desing/pull/4
<br>
P.S.<br><br>
Прокомментируйте пожалуйста этот коммит
https://github.com/Selnapenek/shi-hm1-responsove-desing/commit/a18b71678e3a0d9855befe7bf9c250435c77e8a1 
Интересно узнать, такое написание кода имеет место быть или нет?

