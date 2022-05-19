| Campo| Información|
| -----| ---- |
| Nombre | Salida vehículo  |
| Descripción |Busca el vehículo con el dato placa, si lo encuentra  mostrara en pantalla el saldo a pagar y cuantos cupos quedan en el parqueadero |
| Datos entrada| Placa  |
| Datos salida| Hora de salida, saldo del parqueadero y cupos restantes|
| Actor | Administrador  |
| Requerimiento  base  | R02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/101824603/160944101-317a84f4-6903-4323-8df9-e2578b8f511d.png) |
| Autor | Valentina 25/05/2022|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Salida"| 3. Validar que los datos no estén vacíos  |
| | 4.Validar que el parqueadero no este vacío  |5. Validar cuanto tiempo demoro en el parqueadero|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de salida vehículo|