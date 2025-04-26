# Prerequisitos
- Ubuntu
Es recomendable tener una partición en tu ordenador en la cual tengas el sistema operativo. Sin embargo, utilizando una cierta configuración, es posible realizarlo en una Máquina Virtual

# Instalación
## Sistema Operativo Ubuntu

### 1. Actualización del sistema
Empezaremos con una actualización del sistema operativo usando

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Instalación de Docker
Instalaremos [Docker y Docker Commpose](https://es.wikipedia.org/wiki/Docker_(software)) con el fin de utomatizar el despliegue de aplicaciones dentro de contenedores de software. 
```bash
sudo apt install docker.io docker-compose -y
```
Con el fin de no tener que utilizar ```sudo``` cada cierto tiempo, le daremos permisos a docker.
```b̀ash
sudo usermod -aG docker $USER
newgrp docker
```

Finalmente se comprobará si docker ha sido instalado correctamente.
```b̀ash
docker --version
docker-compose --version
```

El resultado debe dar algo parecido a la siguiente imagen

![image](https://github.com/user-attachments/assets/16ebd2d1-fba1-43cd-8d83-4544f1bdb5d3)

### 3. Crear Archivo "docker-compose.yml"
La creación del archivo es necesaria para poder abrir N8N usando docker.

Crearemos un directorio en el cual guardaremos el archivo
```bash
mkdir ~/n8n-docker
cd ~/n8n-docker
```

Dentro del directorio crearemos el archivo
```bash
nano docker-compose.yml
```

Dentro del archivo se copiará lo siguiente:
```yaml
version: '3.1'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - 5678:5678
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=tu_contraseña_segura
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - TZ=Europe/Madrid
      - N8N_SECURE_COOKIE=false
    volumes:
      - ./n8n_data:/home/node/.n8n

```

Una vez escrito pulsaremos ```Ctrl + O``` y luego ```Enter``` para guardar el archivo y, finalmente, ```Ctrl + X``` para cerrarlo
El archivo sirve para lo siguiente: 
- Versión de Docker Compose que se usa: ```version: '3.1'```
- Definimos qué contenedor queremos lanzar (n8n): ```services```
- La imagen oficial de n8n de Docker Hub: ```image: n8nio/n8n```
- El contenedor se reinicia si falla o al reiniciar Ubuntu: ```restart: always```
- Puerto 5678 abierto para acceder desde el navegador: ```ports```
- Variables de entorno para configurar n8n (usuario, contraseña, zona horaria, etc.): ```environment```
- Persistencia de datos en el disco local (n8n_data): ```volumes```

Le daremos permisos al directorio creado
```bash
cd ~/n8n-docker
sudo mkdir -p ./n8n_data
sudo chown -R 1000:1000 ./n8n_data
```

### 4. Iniciar N8N
Crearemos 3 alias distintos con el fin de iniciar y cerrar N8N de manera más sencilla desde la terminal.

Abriremos el archivo ```~/.bashrc```
```bash
nano ~/.bashrc
```
Añadaremos al final las 3 siguientes lineas
```bash
# Alias para controlar el servidor n8n
alias start_n8n='cd ~/n8n-docker && docker-compose up -d'
alias stop_n8n='cd ~/n8n-docker && docker-compose down'
alias status_n8n='cd ~/n8n-docker && docker-compose ps'
```
Una vez escrito pulsaremos ```Ctrl + O``` y luego ```Enter``` para guardar el archivo y, finalmente, ```Ctrl + X``` para cerrarlo

Para actualizar el archivo ```~/.bashrc``` escribiremos en la terminal también
```bash
source ~/.bashrc
```

Finalmente con los siguientes comandos podremos iniciar, parar y ver el estado de nuestro servidor N8N
```bash
start_n8n
```
```bash
stop_n8n
```
```bash
status_n8n
```

### 5. Abrir N8N
Una vez iniciado el servido N8N deberemos abrirlo en el navegador con el fin de poder crear y editar nuestros flujos
Para ello buscamos nuestra ip en la terminal con 
```bash
ip a
```

Buscaremos la ip que tenga un valor parecido a ```192.168.X.X```.
Finalmente en el buscador del navegador se escribirá
```
http://[IP-ubuntu]:5678
```

## Máquina Virtual Ubuntu
Si en vez de utilizar un sistema ubuntu original es utilizado una máquina virtual, la instalación es exáctamente igual.
Sin embargo, es necesario configurar la red de la máquina virtual como "Bridge" o como "Port Forwarding".