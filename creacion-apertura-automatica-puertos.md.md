**Documentación de la Barra de IPs**

La Barra de IPs es una herramienta que muestra información relevante sobre las direcciones IP asociadas a un dispositivo. Proporciona detalles sobre la dirección IP `localhost`, la dirección IP local de la red y la dirección IP pública del dispositivo. Además, presenta un indicador visual en forma de cuadrado junto a la dirección IP pública para indicar el estado de la conexión y la apertura de puertos.

La información que se muestra en la Barra de IPs se desglosa de la siguiente manera:

1. **Dirección IP `localhost`**: La dirección IP `localhost`, comúnmente conocida como `127.0.0.1`, se refiere al propio dispositivo en el que se está ejecutando un programa o servidor. Para acceder al servidor desde el mismo dispositivo en el que se encuentra alojado, se puede utilizar esta dirección IP. Por ejemplo, si estás ejecutando un servidor en tu computadora, puedes usar la dirección IP `localhost` para conectarte a él.

   Ejemplo: Si estás ejecutando un servidor Minecraft en tu computadora, puedes usar la dirección IP `localhost` para unirte al servidor desde el mismo dispositivo.

2. **Dirección IP Local de la Red**: La dirección IP local de la red es la dirección asignada al dispositivo dentro de una red local. Esta dirección se utiliza para la comunicación interna en la red doméstica y suele tener el formato `192.168.x.x` o `10.x.x.x`. Si deseas conectarte al servidor desde otro dispositivo en la misma red, debes utilizar esta dirección IP.

   Ejemplo: Si tienes un servidor Minecraft ejecutándose en tu computadora y quieres unirte a él desde tu teléfono o tableta conectados a la misma red Wi-Fi, debes utilizar la dirección IP local de la red para conectarte al servidor.

3. **Dirección IP Pública**: La dirección IP pública es la dirección que identifica al dispositivo en Internet y se utiliza para comunicarse con otros dispositivos y servicios en línea. Si deseas que alguien desde fuera de tu red local se conecte al servidor, deberás proporcionarles esta dirección IP.

   Ejemplo: Si tienes un amigo que desea unirse a tu servidor Minecraft desde su casa, deberás proporcionarle la dirección IP pública para que pueda conectarse al servidor.

Al hacer clic en cualquiera de las direcciones IP, se copiará automáticamente al portapapeles, lo que facilita su uso al momento de ingresar la dirección IP en un programa o servidor.

El indicador visual en forma de cuadrado junto a la dirección IP pública indica el estado de la conexión y la apertura de puertos:

- ![Cuadrado Rojo](https://via.placeholder.com/15/FF0000/000000?text=+) Cuadrado Rojo: El cuadrado rojo indica que los puertos 25565 no se han intentado abrir todavía. No se muestra ningún mensaje de advertencia en este estado.

- ![Cuadrado Naranja](https://via.placeholder.com/15/FFA500/000000?text=+) Cuadrado Naranja: El cuadrado naranja indica que el dispositivo está intentando establecer una conexión con el enrutador para abrir los puertos 25565. En este estado, el servidor está en proceso de configuración y espera establecer una conexión exitosa con el enrutador.

- ![Cuadrado Verde](https://via.placeholder.com/15/008000/000000?text=+) Cuadrado Verde: El cuadrado verde indica que la conexión con el enrutador se ha establecido correctamente y los puertos 25565 se han abierto exitosamente. Esto permite que el dispositivo funcione de manera óptima para aplicaciones o servicios que requieran el uso de esos puertos.

- ![Cuadrado Negro](https://via.placeholder.com/15/000000/000000?text=+) Cuadrado Negro: El cuadrado negro indica que ha ocurrido un problema en la conexión con el enrutador o que el enrutador no admite la redirección o creación automática de puertos. En este caso, se muestra un mensaje de advertencia, indicando que se deben abrir los puertos de forma manual si no es posible hacerlo automáticamente.