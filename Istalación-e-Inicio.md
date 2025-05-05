# Prerequisitos
- Ubuntu
Es recomendable tener una partición en tu ordenador en la cual tengas el sistema operativo. Sin embargo, utilizando una cierta configuración, es posible realizarlo en una Máquina Virtual (es necesario configurar la red de la máquina virtual como "Bridge" o como "Port Forwarding"). En este repositorio hablaremos de la instalación de N8N en un Sistema Operativo Ubuntu real.

# Instalación
## Docker
En cuanto la instalación, este método es más sencillo. Sin embargo, si vas a realizar flujos más complejos (como los que se ven en esta Wiki) es recomendable instalar N8N de forma nativa.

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


## N8N de Forma Nativa
Es lo más recomendable si te quieres introducir en proyectos serios y tener un control total sobre los flujos de N8N.

### 1. Actualización del sistema
Empezaremos con una actualización del sistema operativo usando

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Instalar Node.js
La versión recomendada por n8n es la v18
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```
```bash
node -v
npm -v
```

### 3. Instalar N8N de forma Global
Esto permite que se pueda ejecutar N8N desde cualquier lugar del sistema.
```bash
sudo npm install n8n -g
```

### 4. Activar Autenticación Básica (Opcional)
Esto es debido a que n8n se lanza sin contraseña (peligroso si lo explones a internet).
```bash
export N8N_BASIC_AUTH_ACTIVE=true
export N8N_BASIC_AUTH_USER=Usuario_que_desees
export N8N_BASIC_AUTH_PASSWORD=Contraseña_que_desees
n8n
```

### 5. Tener N8N Activo aunque se Cierre la Terminal
Se instalará "pw2" 
```bash
sudo npm install -g pm2
```
Se aplicará lo descrito a "n8n"
```bash
pm2 start n8n --name n8n
pm2 save
```

### 6. Activar N8N al arrancar Ubuntu
```bash
pm2 startup
```
Esto devolverá una linea parecida a ```sudo env ...``` la cual se deberá copiar y ejecutar en la terminal

Finalmente (Opcional) se creará un archivo ".env" para guardar la configuración del entorno separada del sistema y bien organizada.
```bash
mkdir ~/n8n-config
cd ~/n8n-config
nano .env
```

En el archivo se añadirán las siguientes lineas
```env
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=clave_segura
N8N_PORT=5678
```

Se ejecuta el siguiente comando en la terminal para configurar N8N.
```bash
pm2 start n8n --name n8n --env ~/n8n-config/.env
pm2 save
```

# Iniciar N8N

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

# Desinstalar
## Docker
### 1. Parar los Contenedores
Esto detiene y elimina los contenedores en ejecución (pero no borra archivos aún)
```bash
cd ~/n8n-docker
docker-compose down
```

### 2. Verificar los Contenedores Activos y Eliminarlos
```bash
sudo docker ps -a
```
El comando anterior da un listado de los contenedores activos. El cammpo "NAMES será necesario para eliminar el contenedor.
Primero pararemos el contenedor y finalmente lo eliminaremos
```bash
sudo docker stop <CONTAINER ID>
```
```bash
sudo docker rm <CONTAINER ID>
```
Siendo ```<CONTAINER ID>``` la id obtenida con el comando anterior.

### 3. Eliminar Imágenes, Volúmenes y Redes
Borrar la Imagen
```bash
sudo docker rmi n8nio/n8n
```
Borrar el Volumen de Datos (si existe)
```bash
sudo docker volume ls -qf dangling=true | xargs -r sudo docker volume rm
```
Esto puede dar error si no hay nada que borrar (es decir, ya está borrado o nunca se creó)

### 4. Borrar el Directorio del Proyecto
Solo haz esto si no necesitas respaldar los flujos, credenciales o datos:
```bash
cd ~
rm -rf ~/n8n-docker
```
### 4. Desinstalar Docker y Docker Compose
```bash
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo apt purge docker docker.io docker-compose docker-compose-plugin
sudo apt-get autoremove --purge -y
sudo rm -rf /var/lib/docker /etc/docker ~/.docker
```
También puedes quitar el binario manual si lo instalaste así:
```bash
sudo rm /usr/bin/docker
sudo rm /usr/bin/docker-compose
```
Para la imagen, comprueba si el path es correcto con ```which docker``` y ```which docker-compose```

### 5. Comprobar si se ha Desinstalado
```bash
docker --version
docker-compose --version
```
Ambos deberían devolver algo como ```command not found``` o ```No existe el archivo o el directorio```.