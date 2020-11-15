***
## 1.Кнопка управляющая пином

* ### Описание:

Это кнопка которая включает и выключает заданный пин esp.   

![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/017.jpg?raw=true)   

* ### Параметры:   

`pin[12]` номер пина (gpio). Нумерация пинов на плате wemos не совпадает. Нумерацию смотрите [здесь](https://arduinoplus.ru/wp-content/uploads/2018/03/d1-mini.jpg)   

`inv[1]` включить инверсию кнопки   

* ### Использование в сценарии:   

> ![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/018.jpg?raw=true)   

| Сценарий                   | Описание                                                       | 
| -------------------------- | -------------------------------------------------------------- | 
|  **button-out-1 = 1**      |   Если кнопка **button-out-1** будет равна 1                   | 
|  button-out-2 1            |   то включить кнопку **button-out-2**                          | 
|  button-out-3 0            |   то выключить кнопку **button-out-3**                         | 
|  button-out-4 change       |   то изменить состояние **button-out-4** на противоположное    |
|  **end**                   |   конец первого блока сценария                                 |  
 
***
## 3.Широтно импульсная модуляция pwm   

* ### Описание:   

Ползунок в приложении задающий сигнал ШИМ на заданном пине.      

![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/019.jpg?raw=true)   

* ### Параметры:   

`pin[12]` номер пина (gpio). Нумерация пинов на плате wemos не совпадает. Нумерацию смотрите [здесь](https://arduinoplus.ru/wp-content/uploads/2018/03/d1-mini.jpg)   

* ### Использование в сценарии:   

![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/020.jpg?raw=true)     
  
| Сценарий                   | Описание                                                       | 
| -------------------------- | -------------------------------------------------------------- | 
|  **pwm-out-1 > 500**       |   Если кнопка **pwm-out-1** будет больше 500 (=,>,<,>=,<=)     | 
|  pwm-out-2 200             |   то установить **pwm-out-2** в значение 200                   | 
|  **end**                   |   конец первого блока сценария                                 |  

