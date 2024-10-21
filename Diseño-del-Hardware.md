# 3.1. Selección de Componentes

## 3.1.1. Microcontrolador ESP32
El microcontrolador ESP32 fue seleccionado debido a las siguientes características:
* Capacidad de manejar múltiples tareas simultáneas  
* Integración de conectividad WiFi y Bluetooth  
* Bajo consumo de energía  
* Costo accesible 
El ESP32 es el cerebro del sistema IoT, encargado de recopilar datos de los sensores, procesar la lógica de control y comunicarse con la plataforma en la nube.

## 3.1.2. Sensor DHT22  
El sensor DHT22 se eligió por sus mejores prestaciones en comparación con el DHT11:  
* Mayor precisión en las mediciones de temperatura y humedad  
* Rango de medición más amplio (-40°C a 80°C, 0-100% HR)  
* Estabilidad y confiabilidad a largo plazo 
Este sensor es crucial para monitorear las condiciones ambientales dentro de la cámara frigorífica.

## 3.1.3. Sensor de Voltaje ZMPT101B 
El sensor ZMPT101B permite medir el voltaje de entrada a la cámara frigorífica. Esto es fundamental para asegurar que el suministro eléctrico se mantenga dentro de los rangos adecuados y evitar fluctuaciones que puedan afectar el correcto funcionamiento del sistema de refrigeración.

## 3.1.4. Sensor Magnético  
El sensor magnético detecta si la puerta de la cámara frigorífica está abierta o cerrada. Esta información es crucial, ya que una puerta abierta puede provocar un rápido deterioro de las condiciones ambientales y poner en riesgo la calidad de los alimentos almacenados.

## 3.1.5. Actuadores  
Los actuadores seleccionados son: 
* Buzzer: Para emitir alertas sonoras cuando se detecten condiciones anómalas.  
* LEDs: Un conjunto de LEDs de colores (verde, rojo, azul, naranja, cian) para indicaciones visuales del estado del sistema.  
Estos actuadores permiten notificar al personal del restaurante sobre situaciones que requieren atención inmediata.
