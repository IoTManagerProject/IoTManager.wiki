***
## 1.Кнопка управляющая пином

* ### Описание:

> Это кнопка которая включает и выключает заданный пин esp.

> ![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/017.jpg?raw=true)

* ### Параметры:

> `pin[12]` номер пина (gpio). Нумерация пинов на плате wemos не совпадает. Нумерацию смотрите [здесь](https://arduinoplus.ru/wp-content/uploads/2018/03/d1-mini.jpg)

* ### Использование в сценарии:

> ![](https://github.com/IoTManagerProject/IoTManager/blob/LastStableVersion/doc/pictures/018.jpg?raw=true)

| Таблицы              | Это                                                            | 
| -------------------- | -------------------------------------------------------------- | 
| button-out-1 = 1     |   когда кнопка с ID **button-out-1** будет равна 1             | 
|  button-out-2 1      |   включится кнопка **button-out-2**                            | 
| button-out-3 0       |   выключится кнопка **button-out-3**                           | 

`button-out-1 = 1` когда кнопка с ID **button-out-1** будет равна 1  
`button-out-2 1` включится кнопка **button-out-2**    
`button-out-3 0` выключится кнопка **button-out-3**       
`button-out-4 change` изменит свое состояние на противоположное **button-out-4**    
`end`    
