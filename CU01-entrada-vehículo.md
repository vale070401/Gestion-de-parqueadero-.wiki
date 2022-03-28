| Campo| Información|
| -----| ---- |
| Autor | Valentina 27/03/2022|
| Nombre | Entrada vehículo  |
| Descripción |registrar la entrada de los vehículos con los datos de placa, fecha y hora del ingreso, identificación del conductor   |
| Datos entrada| Placa, fecha y hora del ingreso, identificación del conductor  |
| Datos salida| Conductor guardado |
| Actor | Administrador  |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. validar si hay cupos en el parqueadero |
| | 5. si hay cupos enviar mensaje de guardado |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de entrada vehículo|


