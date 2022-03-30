| Campo| Información|
| -----| ---- |
| Autor | Valentina 27/03/2022|
| Nombre | Salida vehículo  |
| Descripción |Registrar la salida de los vehículos con el dato placa  |
| Datos entrada| Placa  |
| Datos salida| Hora de salida y precio del parqueadero|
| Actor | Administrador  |
| Requerimiento  base  | R01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/101824603/160944101-317a84f4-6903-4323-8df9-e2578b8f511d.png) |


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar cuanto tiempo demoro en el parqueadero |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de salida vehículo|