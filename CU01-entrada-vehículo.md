| Campo| Información|
| -----| ---- |
| Nombre | Entrada vehículo  |
| Descripción |Registrar la entrada de los vehículos con los datos de placa, fecha y hora del ingreso, identificación del conductor   |
| Datos entrada| Placa, fecha y hora del ingreso, identificación del conductor  |
| Datos salida| Código de guardado, placa del vehículo y día hora de ingreso|
| Actor | Administrador  |
| Requerimiento  base  | R01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/101824603/160655426-b38e868a-2ba0-4226-93aa-65c7c99e198e.png)|
| Autor | Valentina 27/03/2022|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar si hay cupos en el parqueadero |
| | 5. Si hay cupos enviar mensaje de guardado |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de entrada vehículo|


