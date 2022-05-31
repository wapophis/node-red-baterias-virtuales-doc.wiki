# Descripción
Con la sálida de productos coherentes que simulan una bateria en los periodos de facturación y para aquellos que contais con instalación solar en casa, y que quereis saber si os saldria realmente rentable la contratación del producto de Bateria Virtual de próxima Energia, me pareció necesario disponer de un software que pudiera dar los datos en tiempo real de la carga teórica de dicha bateria.

La precisión de la misma está en estudio actualmente y sólo tiene fines informativos, siendo una estimación de la carga definitiva que pueda llegarte en la factura.

Actualmente las lecturas están solamente disponibles si:
- Tienes un inversor solax y la api activa. A través del nodo solax-cloud-api-client podrás obtener las lecturas. En este caso la máxima precisión que da seria de lecturas de 5 minutos. 

- Sacas las lecturas de producción, vertido y consumo de tu smart meter a través de mqtt o modbus y las tienes disponibles en node-red. En tal caso necesitarás un nodo función que transforme las lecturas del meter en BatterySlots que serán acumulados en el nodo de balance-neto-horario. 

## Prerequisitos
 - nodered
 - influxdb
 - grafana

## Instalación
 

## Configuración

