# Telegram
## Creación de un Bot
Una vez descargado [Telegram](https://es.wikipedia.org/wiki/Telegram) buscamos en la lupa el nombre de "BotFather".

![image](https://github.com/user-attachments/assets/2af76e19-328c-435f-895b-21e1c27c9d66)

Comenzaremos el chat escribiendo ```/newbot``` y seguiremos con los pasos como nos diga el chat.

![image](https://github.com/user-attachments/assets/f632fa75-5c4f-40e7-8197-644a968e2465)

Una vez creado el bot le daremos al primer enlace del último mensaje, en el caso de la imagen anterior: ```t.me/Probando_N8N_bot```

Ya dentro del bot le damos al botón de "Start" (en caso de que no haya, escribimos "/start"). Tras el comando escribiremos cualquier mensaje para que el bot sepa de donde vienen los mensajes.

![image](https://github.com/user-attachments/assets/2300e6c7-fdd1-45dc-bd8d-5d24dc7b553a)

Una vez hablado con el bot, escribiremos en el navegador lo siguiente: ```https://api.telegram.org/bot<tu_token>/getUpdates```. Siendo <tu_toketn> la cadena de caracteres dada en el último mensaje del BotFather. En el caso del ejemplo, la url será: ```https://api.telegram.org/bot7784741050:AAGERvPXwgMG-zzo9i6oLltrxBCikyqK8tg/getUpdates```.

Se mostrará una "id" la cual, junto al token, serán las credenciales necesarias en N8N. Si no aparece, volved a escribirle al bot y recargar la página.

![image](https://github.com/user-attachments/assets/05818c5c-950e-44fa-b8c4-f69ef8be3c6e)

## Añadir los Nodos en N8N
En N8N pondremos un nodo trigger de telegram, el cual empezará el flujo en el momento en el que se realice una acción (en este caso eligiremos "on message" con el fin de iniciar el flujo cuando enviemos un mensaje desde telegram).

![image](https://github.com/user-attachments/assets/a07132e9-f4d2-467b-9f51-921937052e87)

Añadiremos una acción despues del trigger. Esta acción será la de enviar un mensaje (send a text message).

![image](https://github.com/user-attachments/assets/9fc3fa09-1488-41b2-b025-6e08b874ddcf)

Al ponerlos en fila haremos que cuando N8N reciba un mensaje desde telegram, envíe otro a tu telegram.

![image](https://github.com/user-attachments/assets/fabd8ccc-9695-4536-97d4-ce37623bd7e9)

Para utilizar un nodo trigger de telegram es necesario utilizar una url segura (https). Al utilizar n8n utilizamos la url ```http://localhost:5678```. Para cambiarla a una url segura necesitaremos crear un puente utilizando [cloudflared](https://github.com/cloudflare/cloudflared). La instalación de "cloudflared" se encuentrá al final de esta página.
Una vez instalado añadimos el siguiente alias.
```bash
nano ~/.bash_aliases
```
```bash
alias cloudflared_n8n='
pkill -f "cloudflared tunnel" 2>/dev/null
echo "🌐 Iniciando nuevo túnel con Cloudflared..."
cloudflared tunnel --url http://localhost:5678 > ~/.cloudflared_log.txt 2>&1 &

echo "⌛ Esperando a que se genere la URL..."
while true; do
  URL=$(grep -a -o "https://[a-zA-Z0-9.-]*\.trycloudflare\.com" ~/.cloudflared_log.txt | head -n 1)
  if [[ -n "$URL" ]]; then
    echo "✅ URL detectada: $URL"
    break
  fi
  sleep 1
done

pm2 delete n8n 2>/dev/null

WEBHOOK_URL=$URL \
N8N_EDITOR_BASE_URL=$URL \
N8N_HOST=$(echo $URL | sed "s~https://~~") \
pm2 start n8n --name n8n

pm2 save
'
```
Una vez escrito pulsaremos ```Ctrl + O``` y luego ```Enter``` para guardar el archivo y, finalmente, ```Ctrl + X``` para cerrarlo.

El alias ```cloudflared_n8n``` hace lo siguiente
- Mata cualquier proceso previo de cloudflared
- Inicia un nuevo tunel y espera hasta capturar la URL pública HTTPS
- Reinicia n8n completamente añadida la nueva URL

## Añadir las Credenciales a los Nodos
Como se observa en la última imagen, hay unas exclamaciones en los nodos (advirtiendo de que hay un error). Esto es debido a que no hemos añadido las credenciales anteriores (el token).

Para añadirlas, entraremos dentro de cualquiera de los nodos. Una vez dentro crearemos una nueva credencial.

![image](https://github.com/user-attachments/assets/6c671e8e-2b0b-49d6-900f-387ee0fd1ae6)

En ella pondremos el token

![image](https://github.com/user-attachments/assets/69952081-daae-4467-aa75-122d556f2ce1)

Finalmente, para enviar datos a telegram desde N8N necesitaremos poner la ID del bot al que le queremos enviar la información.

![image](https://github.com/user-attachments/assets/0bb9163f-09cc-45cb-89b1-85ef030a41e1)


## Prueba
El flujo anterior se ha completado y los campos del nodo "send Message" se han cambiado por los siguientes.

![image](https://github.com/user-attachments/assets/b0984d58-3147-4150-93ba-bafe65b49b4b)

Esto hace que el bot de telegram devuelva el mismo mensaje que el usuario le haya enviado.
(Al ejecutar un flujo, se puede observar todo lo que ha ocurrido en él en la pestaña superior de "Executions")

![image](https://github.com/user-attachments/assets/40b1fc78-b907-470e-b626-32beacd79161)


# Whatsapp
## Twilio
[Twilio](https://es.wikipedia.org/wiki/Twilio) va a ser nuestra API para conectarnos con Whatsapp.
Para utilizarla deberemos acceder a [https://www.twilio.com/](https://www.twilio.com/) y registrarnos tanto con nuestro correo como nuestro teléfono.
Para poder utilizarlo como chat, una vez dentro de TWilio accede a: Account Dashbpard > Develop > Messaging > Try it out > Send a WhatsApp message

![image](https://github.com/user-attachments/assets/17f12ae3-c632-496a-a145-5df8bd36e285)

En el apartado "Sandbox" agrega al número de teléfono que te pone y una vez tengas el chat de whatsapp con él, escribele el mensaje que pone debajo (algo parecido a ```join bright-tiger```)

## Nodos en N8N
Una vez registrados se utilizarán 2 nodos al igual que en telegram (uno para recibir mensajes y otro para enviarlos).

![image](https://github.com/user-attachments/assets/6ca2171a-3344-4d5b-8239-1bf8e23cab7a)

### Nodo Webhook
Este nodo activará el flujo al enviar un mensaje al chat que tenemos con Twilio. 
Para ello, tendremos que configurarlo de la siguiente manera.

![image](https://github.com/user-attachments/assets/08f021ae-8ccc-458d-a176-02ea75a8c5ad)

Por otro lado, en Twilio deberemos configurar a que URL llamar cuando escribamos un mensaje en el chat de Twilio. Para ello volveremos a Twilio > Account Dashbpard > Develop > Messaging > Try it out > Send a WhatsApp message. Aquí añadiremos en el campo "POST" la URL dada por cloudflared a la que le añadiremos ```/webhook/whatsapp-in```

![image](https://github.com/user-attachments/assets/6f8c303a-7d18-4d07-9ee5-0aa0676ffea0)

![image](https://github.com/user-attachments/assets/b4e67237-6155-4697-bd45-73a859b1179f)

Con todo esto, cuando escribamos en el chat de Twilio se iniciará el flujo.

### Nodo Http Request
Este nodo enviará desde N8N un mensaje a nuestro chat de Whatsapp.
Para ello deberemos configurarlo de la siguiente manera.

![image](https://github.com/user-attachments/assets/23c5ca6d-a231-475b-bffa-70edaa7fb3ec)
![image](https://github.com/user-attachments/assets/bd6d8506-0074-43d4-8460-dd9906cacff3)

La URL tendrá el siguiente formato
```
https://api.twilio.com/2010-04-01/Accounts/<Account SID>/Messages.json
```
La credencial tendrá el siguiente formato
- Username: Account SID
- Password: Auth Token

Tanto la SID como el Token se encuentran en Twilio > Account Dashboard.

## Automatización
Utilizando Twilio no se puede automatizar el hecho de poner la URL nueva dada por "cloudflared" en el campo POST anteriormente mencionado.
Ha de ponerse de forma manual.

## Prueba
Los nodos se han configurado como se ha dicho anteriormente. Prueba de ello es la siguiente.

![image](https://github.com/user-attachments/assets/de274edd-daa9-48b8-a37d-3ea43dd91f5a)


# Open AI
## Obtención de Credenciales y Uso
Antes de nada hay que decir que el uso de la API de Open AI no es gratuita. Y además, el hecho de tener el ChatGPT premium no significa que hayas pagado la API.

Una vez sabido esto deberemos registrarnos en [OpenAI Platflorm](https://platform.openai.com/signup).
Ya registrados creamos una nueva [API key](https://platform.openai.com/account/api-keys)
Esta key no se volverá a mostrar. Si se pierde se debera borrar y crear otra. 
Finalmente habrá que [pagar](https://platform.openai.com/account/billing/overview). La API de Open AI cobra por palabra enviada y recibida. Sin embargo, los precios son muy bajos (se pueden observar en la Web). Es recomendable aportar un 5€ y rellenar el bote cuando no te deje enviar más mensajes. Una vez pulsado el enlace, haz click en "Set up paid account".

## Nodo
Una vez añadido en nodo "AI Agent" se puede añadir el modelo de Open AI. Al introducirse en él se añadirán las credenciales (la API key obtenida anteriomente).

![image](https://github.com/user-attachments/assets/02e02a1a-3cbf-4247-8ce9-bf0379783551)

El nodo "AI Agent tiene 4 entradas. Estás entradas son las siguientes.
- Prompt a enviar al modelo de IA.
. Modelo de IA a utilizar (en este caso Open AI)
- Memoria (podemos hacer que recuerde las últimas "X" conversaciones)
- Herramientas (para apoyarse en su respuesta puede utilizar una hoja de cálculo, Wikipedia...)

## Pruebas
Se puede observaro como para responder el segundo mensaje tiene la información del primero.

![image](https://github.com/user-attachments/assets/6947563e-e041-48ed-a96d-91970fb2f938)

# Google Drive

## Credenciales
Para obtener las credenciales deberemos acceder al siguiente enlace [https://console.cloud.google.com](https://console.cloud.google.com). 
Una vez registrados creamos un nuevo proyecto.

![image](https://github.com/user-attachments/assets/04094892-df1f-4bf0-af05-157ac3ecad5c)

Tras crear el proyecto accedemos a ```APIs y servicios > Biblioteca```

![image](https://github.com/user-attachments/assets/d36cd54c-ca27-4bea-b40e-002e9fd536ba)

Buscaremos la API deseada (en nuestro caso "Google Sheets API") y la habilitaremos.

Ya habilitada, accederemos al apartado de "Credenciales"

![image](https://github.com/user-attachments/assets/a1bfcd8b-66c7-4126-8472-164fea818d80)

En la parte superior crearemos una nueva credencial del tipo "Cuenta de servicio"

![image](https://github.com/user-attachments/assets/61751253-c376-4e86-8b03-c9f84fec4289)

Una vez creada, accederemos a ella y nos dirigiremos al apartado de "Claves". Crearemos una nueva clave pulsando "Agregar clave".

![image](https://github.com/user-attachments/assets/538fcdb3-1fef-4ccc-8156-9b4ff5d41e6a)

Esta clave será de tipo JSON. Al crearla se descargarán las credenciales ("client_email" y "private_key") que se utilizarán en N8N.

Finalmente, las hojas de cálculo que queramos utilizar en N8N se deberán compartir con el email dado por el campo "client_email" con permisos de "Editor".


## Nodos
## Prueba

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
Queremos que al ejecutar el comando ```start_n8n``` en la terminal, se inicie todo de forma automática. Para ello tendremos que cambiar el alias.

Como el alias es muy grande borraremos las 3 lineas de código que añadimos al principio en el archivo "~/.bashrc".
Crearemos el archivo "~/bash_aliases" con el fin de poner todos los alias ahí.
```bash
nano ~/.bash_aliases
```

Dentro del archivo añadimos estas lineas
```yaml
# Alias para controlar el servidor n8n
alias start_n8n='
cd ~/n8n-docker && \
docker-compose up -d && \
sleep 5 && \
cloudflared tunnel --url http://localhost:5678 > ~/cloudflared_log.txt &
sleep 8 && \
URL=$(grep -o "https://[^ ]*" ~/cloudflared_log.txt | head -n 1) && \
curl -X POST -H "Content-Type: application/json" -d "{\"url\":\"$URL\"}" http://localhost:5678/webhook/cloudflared-capture
'

alias stop_n8n='cd ~/n8n-docker && docker-compose down'
alias status_n8n='cd ~/n8n-docker && docker-compose ps'
```

Una vez escrito pulsaremos ```Ctrl + O``` y luego ```Enter``` para guardar el archivo y, finalmente, ```Ctrl + X``` para cerrarlo

El alias ```start_n8n``` hace lo siguiente
- Se mueve a la carpeta donde tienes docker-compose.yml: cd ~/n8n-docker
- Levanta los servicios (n8n) en segundo plano: docker-compose up -d
- Espera 5 segundos para que n8n arranque: sleep 5
- Crea un túnel HTTPS y guarda el log en cloudflared_log.txt: cloudflared tunnel ...
- Espera que cloudflared genere la URL: sleep 8
- Extrae la primera URL HTTPS que aparezca en el log: grep ...
- Envía esa URL al webhook de n8n para actualizar docker-compose.yml: curl -X POST ...

Para actualizar el archivo escribiremos
```bash
source ~/.bash_aliases
```

Por ahora no haremos nada más

### Flujo de Automatización
1. Creamos un nodo Webhook con la siguiente configuración:

![image](https://github.com/user-attachments/assets/58b6650b-4d9c-47a1-80c0-a7d5faa31078)

2. Creamos un nodo Code con el siguiente código
```javascript
return [
  {
    json: {
      url: $json.url
    }
  }
];
/home/chenfus/n8n-docker
```