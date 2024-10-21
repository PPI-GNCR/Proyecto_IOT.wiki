# Componentes

La arquitectura del sistema IoT consta de los siguientes componentes principales:
1. Dispositivos IoT:

1.1. Microcontrolador ESP32: El microcontrolador ESP32 fue seleccionado debido a su capacidad de manejar múltiples tareas, incluyendo conectividad WiFi y gestión de sensores/actuadores. Sus características de bajo costo y consumo energético lo hacen ideal para este tipo de aplicaciones IoT.

1.2. Sensores  
 * DHT22 (temperatura/humedad): El sensor DHT22 se eligió por su mayor precisión y rango de medición extendido en comparación con el DHT11. Este sensor proporciona mediciones precisas de temperatura y humedad ambiente, cruciales para el control de la cámara frigorífica.  
* ZMPT101B (voltaje): El sensor ZMPT101B permite monitorear la estabilidad del suministro eléctrico, lo cual es fundamental para asegurar el correcto funcionamiento de la cámara de refrigeración.  
* Sensor magnético (puerta): El sensor magnético detecta el estado de apertura/cierre de la puerta de la cámara frigorífica, permitiendo identificar situaciones en las que la puerta queda abierta y compromete las condiciones ambientales.

1.3. Actuadores: buzzer, LEDs.  
El sistema utiliza un buzzer para alertas sonoras y un conjunto de LEDs para indicadores visuales. Estos actuadores permiten notificar al personal del restaurante sobre condiciones ambientales fuera de los rangos aceptables.

2. Comunicación:

2.1. Protocolo MQTT para envío de datos a la nube

3. Plataforma en la Nube (Azure):

3.1. Azure IoT Hub: Recepción y gestión de datos de dispositivos IoT

3.2. Azure Stream Analytics: Procesamiento en tiempo real de datos

3.3. Azure SQL Database: Almacenamiento histórico de datos

3.4. Azure Functions: Ejecución de acciones automatizadas

3.5. Power BI: Visualización y análisis de datos


# Diagrama de Arquitectura

Figura 1. Diagrama de Arquitectura

[![](https://mermaid.ink/img/pako:eNplkLFuwjAQhl_Fupks7ZYBKSFQIoEESjYnwxEfJFJiI-esigLvXtcklap6uvu_zzf8d2iMIojhYvHaijKrtPAvlwXp0VgaaxFFS5HIdXF4f6tfdN4C2sqkYYcqyP94tHzsj2X5EKlMvpwlkZtSbN1pMtNwYjWxgi3hIBKN_Y27Zj63ClI2S8edyJDxhCP9EdaTsHG64c7o-XsW6EYezCdZkeZTvA7xh0x6soxjDQsYyA7YKd_G_cepgFsaqILYj4rO6HquoNJPr6JjU9x0AzFbRwuwxl1aiM_Yj35zV4VMWYe-1eE3JdWxsftX36H25zcYnXaD?type=png)](https://mermaid.live/edit#pako:eNplkLFuwjAQhl_Fupks7ZYBKSFQIoEESjYnwxEfJFJiI-esigLvXtcklap6uvu_zzf8d2iMIojhYvHaijKrtPAvlwXp0VgaaxFFS5HIdXF4f6tfdN4C2sqkYYcqyP94tHzsj2X5EKlMvpwlkZtSbN1pMtNwYjWxgi3hIBKN_Y27Zj63ClI2S8edyJDxhCP9EdaTsHG64c7o-XsW6EYezCdZkeZTvA7xh0x6soxjDQsYyA7YKd_G_cepgFsaqILYj4rO6HquoNJPr6JjU9x0AzFbRwuwxl1aiM_Yj35zV4VMWYe-1eE3JdWxsftX36H25zcYnXaD)