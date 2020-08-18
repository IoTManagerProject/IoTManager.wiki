Приложение iot Manager способно подключаться к mqtt брокеру. 

Порядок взаимодействия:

**1.** получаем на устройстве (esp8266/32/raspberry pi) сообщение `HELLO` которое отправляет приложение в топик `/prefix` при подключении к брокеру   
**2.** по его получению отправляем в топик `/prefix/termostat/config` json текст виджета из widget collection    
где `termostat` - имя устройства

К примеру мы отправили такой текст:

`{    `     
`"widget": "anydata",    `      
`"descr": "Anydata",    `       
`"topic": "/prefix/termostat/temperature1",    `       
`"after": "C",     `      
`}`       

В котором:

`"topic": "/prefix/termostat/temperature1"` - это теперь топик данного виджета   
`"after": "C"` это символ который появится после цифры, символ единиц измерения   

**3.** Теперь мы хотим послать данные в наш виджет. Для этого мы берем его топик `/prefix/termostat/temperature1` и добавляем слово `status`   
Получаем `/prefix/termostat/temperature1/status` Любые данные отосланные в этот топик отобразятся в нашем виджете


