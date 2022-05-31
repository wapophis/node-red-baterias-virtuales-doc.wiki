# Descripción
Con la sálida de productos coherentes que simulan una bateria en los periodos de facturación y para aquellos que contais con instalación solar en casa, y que quereis saber si os saldria realmente rentable la contratación del producto de Bateria Virtual de próxima Energia, me pareció necesario disponer de un software que pudiera dar los datos en tiempo real de la carga teórica de dicha bateria.

La precisión de la misma está en estudio actualmente y sólo tiene fines informativos, siendo una estimación de la carga definitiva que pueda llegarte en la factura.

Actualmente las lecturas están solamente disponibles si:
- Tienes un inversor solax y la api activa. A través del nodo solax-cloud-api-client podrás obtener las lecturas. En este caso la máxima precisión que da seria de lecturas de 5 minutos. 

- Sacas las lecturas de producción, vertido y consumo de tu smart meter a través de mqtt o modbus y las tienes disponibles en node-red. En tal caso necesitarás un nodo función que transforme las lecturas del meter en BatterySlots que serán acumulados en el nodo de balance-neto-horario. 

## Prerequisitos
 - Lecturas de tu smart-meter.
 - Nodered
 - Influxdb
 - Grafana

## Instalación
 
Una vez instalado todo lo necesario especificado en pre-requisitos, puedes descargar el flujo actual de nodered e importarlo en tu nodered, los nodos actualizados están disponibles en nodered, e indexados en el propio flujo. 

## Configuración

  * solax-cloud-api-client: 
    Si vas a leer desde el api de solax cloud configura las propiedades del nodo del siguiente modo: 
      * Api Token: es el token de la api que podras encontrar en el solax cloud en la sección servicios. 
      * SN: corresponde al numero de serie de tu inversor. 
      * Solax cloud endpoint: Dejar el valor por defecto. 
      * Refresh Solax Cloud Api Endpoint: Número de segundos en los que las lecturas serán refrescadas, por defecto 300 segundos, 5 minutos para cada lectura.

   * virtual-battery-solax-slotter:  Este nodo no tiene configuración alguna, es necesario para adaptar las lecturas de solax cloud a las lecturas que requiere el balance neto horario. **Puedes utilizarlo como referencia** para realizar la función de mapeo entre las lecturas de tu meter y el  nodo de balance-neto-horario.  

   * virtual-battery-balance-neto-horario: Este nodo es primordial para calcular correctamente la carga de tu bateria. Sólo es configurable el tiempo de reseteo del mismo en el que pondrá sus valores a cero, por defecto su valor es el correspondiente a una hora en milisegundos. Este nodo recibira lecturas de tu función de mapeo con los siguientes requisitos.

|INPUT PAYLOAD | DESCRIPTION
|---------------|:------------:|
| readTimeStamp | Marca de tiempo a la cual corresponde la lectura. ISO FORMATTED DATE STRING [2022-05-30T14:48:54].|
|length         | Cada slot de bateria representa una lectura discreta de tu meter, este campo especifica cada cuantos milisegundos se produce dicha lectura. |
|producedInWatsH| Dato de producción de tu planta solar, obtenido de tu meter en watios por hora. Unit of measure: Wat per Hour|
|feededInWatsH  | Dato de vertido a red, obtenido de tu meter, será positivo cuando estés enviando energia a la red, y negativo cuando estés consumiendo energía de la red. La unidad de medida es Atios por hora |
|consumedInWatsH| Energía consumida, formalmente es la diferencia entre la energia producida y la energia vertida.Medida en watios hora | 

