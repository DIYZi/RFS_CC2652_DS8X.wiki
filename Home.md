# Zigbee датчик температуры 8х канальный

![RFS_R8X](https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x.jpg)

Zigbee датчик температуры 8х канальный для сенсоров DS18B20 реализован на базе zigbee модуля RFstar RF-BM-2652P2, с возможностью замены/обновления/корректировки прошивки через встроенный порт USB type-C. Родился проект в связи с потребностью контролировать температуру на выходе с коллектора водяного теплого пола - на каждом трубе.

## Заглянем под капот этой крошке.

![PCB](https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_1.jpg)

Описание элементов платы датчика:
1. Разъем питания и программирования USB Type-C
2. SBL системная кнопка - инициализация режима загрузчика прошивки
3. RST системная кнопка - перезагрузка/переподключение  Zigbee модуля
4. 4х контактный разъем программирования Zigbee модуля с помощью программатора cJTAG, в случае ошибочной загрузки прошивки без включённого SBL
5. с 1 по 8 контакты (желтые) для подключения 8 сенсоров DS18b20
6. красные (3.3V) и черный (GND) контакты для питания сенсоров DS18b20
7. зеленый led индикатор наличия питания 3.3V и синий led индикатор для контроля работы zigbee модуля(на фото ниже)
8. при необходимости на плате предусмотрены 2 контакта под пайку для внешнего питания от 5 вольт (на фото ниже)

![POWER](https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_2.jpg)

## Питание и подключение датчика к системам умного дома.

> [!WARNING]
> Сначала отключить питание датчика, потом разрешено подключение сенсоров DS18b20!

Устройство рассчитано на питание через USB Type-C, напряжением 5 вольт и ток потребления составляет не более 0.6А! 
* Не 9-20 вольт, а именно 5 вольт!
* подойдет любая стандартная зарядка для телефона с выходом 5 вольт и током до 2 ампер
* пожалуйста, не используйте ново-модные скоростные автоматические зарядки

Перед спариванием устройства:

1. расположите датчик температуры как можно ближе к координатору
2. включите режим сопряжение (join) на координаторе
3. подключите кабель питания к разъёму USB Type-C

Для инициализации режима спаривания устройства требуется сделать любое из этих действий:

1. подайте питание и нажмите подряд 4 раза кнопку RST на плате
2. или подайте питание, ждем 2 секунды, выключаем питание, повторите этот цикл три раза

***Если устройство не передает информацию или в last seen Вы видите что оно долго не откликается, произведите повторное спаривание.***

Датчик температуры поддерживается в ZIGBEE2MQTT (стандартный конвертер PTVO), ZHA (стандартные кластеры без внешнего квирка), HOMEd, SPRUT-HUB (через кастомный шаблон) и  в шлюзе SLS (228 конвертер PTVO)!

Датчик полностью поддерживается в: 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html)(стандартный конвертер PTVO)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)(стандартные кластеры)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (228 конвертер PTVO)
* [***SPRUT HUB***](https://wiki.spruthub.ru/)(через кастомный шаблон)
* [***Yandex Zigbee HUB***](https://alice.yandex.ru/smart-home/hub)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_Z2M.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_HOMED_ZHA.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_SLS.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_YANDEX.jpg"/>
<br>
</div>

## Прошивка для данного датчика, как собрать ее и прошить.

Прошивка для данного датчика собрана в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), а актуальный релиз программы PTVO тут [***LaRFS_CC2652_DS8X download***](https://ptvo.info/download/ptvo-firmware-laRFS_CC2652_DS8X.zip)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_PTVO1.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_PTVO2.jpg"/>
<br><br>
</div>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_DS8X/tree/main/files/FW_DS8x_070925.rar) <sup>**- здесь можно скачать прошивку и конфиг файл для PTVO**</sup>
<br><br>

***ВНИМАНИЕ!*** не забудьте при сборке новой прошивки проверить, что включен SBL, и активировать его на пин **P15**, иначе прошивка через USB не будет больше доступна! и исправить это можно будет только с помощью специального программатора.
<br><br>
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_PTVO3.jpg"/>
<br><br>

Первый способ прошивки через встроенный USB-UART CH340 [***драйвер тут***](https://www.wch-ic.com/downloads/CH341SER_EXE.html), с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases).<br>
Второй способ прошивки через DEBUG JTAG контакты на плате.<br>
Как прошивать с помощью программатора [***J-link V9-V11***](https://aliexpress.ru/item/1005004471916630.html) описано в статье на сайте проекта [***МОДКАМ***](https://modkam.ru/2019/08/08/proshivaem-ss2538-s-pomoshhju-j-link/).<br>
</div>

Для заливки своей прошивки в реле через USB требуется:

1. отключить устройства от сетевого питания! (обязательно)
2. зажать и не отпуская кнопку SBL подключить к USB, и далее залить прошивку с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_DS8X/blob/main/images/RFS_DS8x_ZGW.jpg"/>
<br>
после удачной прошивки Вы увидите вот такой результат
<br><br>
</div>

## Незаданные вопросы и ответы на них

1. можно ли подключить другие 1Wire сенсоры?
 - да можно из списка поддерживаемых в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/)
2. можно ли подключать сенсоры I2C и какие?
 - да можно из списка поддерживаемых в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), но для этого понадобится использовать по 2 выхода на каждый отдельный сенсор
3. сколько максимально можно подключить сенсоров?
 - ограничение максимальное при использовании Prem версии прошивки 16 каналов входов или выходов

## Видео гайд про это реле а также вся документация

[![RFS_DS8x](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://youtu.be/9x90-iPccW8)  <sup>**- подробное видео о моем предыдущем релизе 8х канального датчика температуры от известного блогера Павла**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_DS8X/tree/main/files) <sup>**- Gerber/BOM/схема/Firmware/3D-case для всех кто желает самостоятельно изготовить этот реле**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/ds8x_rf-bm-2652p2) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/RFS_CC2652_DS8X/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!