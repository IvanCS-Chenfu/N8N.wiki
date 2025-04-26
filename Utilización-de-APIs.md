# Telegram
## Creación de un Bot
Una vez descargado [Telegram](https://es.wikipedia.org/wiki/Telegram) buscamos en la lupa el nombre de "BotFather".

![image](https://github.com/user-attachments/assets/2af76e19-328c-435f-895b-21e1c27c9d66)

Comenzaremos el chat escribiendo ```/newbot``` y seguiremos con los pasos como nos diga el chat.

![image](https://github.com/user-attachments/assets/f632fa75-5c4f-40e7-8197-644a968e2465)

Una vez creado el bot le daremos al primer enlace del último mensaje (en el caso de la imagen anterior: t.me/Probando_N8N_bot)

Ya dentro del bot le damos al botón de "Start" (en caso de que no haya, escribimos "/start"). Tras el comando escribiremos cualquier mensaje para que el bot sepa de donde vienen los mensajes.

![image](https://github.com/user-attachments/assets/2300e6c7-fdd1-45dc-bd8d-5d24dc7b553a)

Una vez hablado con el bot, escribiremos en el navegador lo siguiente: ```https://api.telegram.org/bot<tu_token>/getUpdates```. Siendo <tu_toketn> la cadena de caracteres dada en el último mensaje del BotFather. En el caso del ejemplo, la url será: ```https://api.telegram.org/bot7784741050:AAGERvPXwgMG-zzo9i6oLltrxBCikyqK8tg/getUpdates```.

Se mostrará una "id" la cual, junto al token, serán las credenciales necesarias en N8N

![image](https://github.com/user-attachments/assets/05818c5c-950e-44fa-b8c4-f69ef8be3c6e)

## Añadir los Nodos en N8N
En N8N pondremos un nodo trigger de telegram, el cual empezará el flujo en el momento en el que se realice una acción (en este caso eligiremos "on message" con el fin de iniciar el flujo cuando enviemos un mensaje desde telegram).

![image](https://github.com/user-attachments/assets/a07132e9-f4d2-467b-9f51-921937052e87)

Añadiremos una acción despues del trigger. Esta acción será la de enviar un mensaje (send a text message).

![image](https://github.com/user-attachments/assets/9fc3fa09-1488-41b2-b025-6e08b874ddcf)

Al ponerlos en fila haremos que cuando N8N reciba un mensaje desde telegram, envíe otro a tu telegram.

![image](https://github.com/user-attachments/assets/fabd8ccc-9695-4536-97d4-ce37623bd7e9)


## Añadir las Credenciales a los Nodos
Como se observa en la última imagen, hay unas exclamaciones en los nodos (advirtiendo de que hay un error). Esto es debido a que no hemos añadido las credenciales anteriores (el token).

P̀ara añadirlas, entraremos dentro de cualquiera de los nodos. Una vez dentro crearemos una nueva credencial.

![image](https://github.com/user-attachments/assets/6c671e8e-2b0b-49d6-900f-387ee0fd1ae6)

En ella pondremos el token

![image](https://github.com/user-attachments/assets/69952081-daae-4467-aa75-122d556f2ce1)

Finalmente, para enviar datos a telegram desde N8N necesitaremos poner la id del bot al que le queremos enviar la información.

![image](https://github.com/user-attachments/assets/0bb9163f-09cc-45cb-89b1-85ef030a41e1)


## Prueba

# Whatsapp
# Open AI
# Google Drive
# Banco

# Necesidades
## Cloudflared
La mayoria de APIs que vamos a utilizar necesitan una url de dominio seguro (HTTPS en vez de HTTP). Para ello vamos a utilizar "Cloduflared".

### Instalación
En una terminal de ubuntu ejecutamos los siguientes comandos

Actualiza el sistema:
```bash
sudo apt update && sudo apt upgrade -y
```

Descarga el ejecutable:
```bash
wget -O cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
```

Dale permisos de ejecución:
```bash
chmod +x cloudflared
```

Mueve el binario a /usr/local/bin para tenerlo disponible globalmente:
```bash
sudo mv cloudflared /usr/local/bin/
```

Comprueba que todo esté bien instalado:
```bash
cloudflared --version
```

### Cambio de Alias

### Flujo de Automatización
