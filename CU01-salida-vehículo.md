| Campo| Información|
| -----| ---- |
| Autor | Valentina 27/03/2022|
| Nombre | Salida vehículo  |
| Descripción |Registrar la salida de los vehículos con el dato placa  |
| Datos entrada| Placa  |
| Datos salida| Hora de salida y precio del parqueadero|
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
| | 4. Validar cuanto tiempo demoro en el parqueadero |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de salida vehículo|