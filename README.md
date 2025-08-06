# Configuración de WSL, Node.js, Git y SSH para Desarrollo

Este documento describe paso a paso cómo configurar tu entorno de desarrollo usando **WSL (Windows Subsystem for Linux)**, incluyendo la instalación de Node.js, la configuración de Git con autenticación SSH y la preparación de proyectos con control de versiones.

---

## 1. Configurar WSL

### 1.1. Instalar y configurar WSL
1. Abre PowerShell y ejecuta:
   ```powershell
   wsl --install
   ```
2. Reinicia tu computadora si es necesario.
3. Una vez instalado, configura Ubuntu como tu distribución predeterminada:
   ```powershell
   wsl --set-default Ubuntu
   ```

### 1.2. Verificar WSL
Ejecuta:
```bash
wsl --list --verbose
```

Esto debería mostrar algo como:
```
NAME                   STATE           VERSION
* Ubuntu               Running         2
```

---

## 2. Configurar Node.js y pnpm

### 2.1. Instalar `nvm` (Node Version Manager)
Para gestionar versiones de Node.js:
1. Ejecuta:
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
   ```
2. Carga `nvm` en tu terminal:
   ```bash
   source ~/.bashrc
   ```
3. Verifica que `nvm` está instalado:
   ```bash
   nvm --version
   ```

### 2.2. Instalar Node.js
1. Instalar la última versión LTS de Node.js:
   ```bash
   nvm install --lts
   ```
2. (Opcional) Instalar una versión específica, por ejemplo, `24.5`:
   ```bash
   nvm install 24.5
   ```
3. Configurar la versión predeterminada:
   ```bash
   nvm alias default lts
   ```

### 2.3. Instalar `pnpm`
1. Instala `pnpm` globalmente:
   ```bash
   npm install -g pnpm
   ```
2. Verifica la instalación:
   ```bash
   pnpm -v
   ```

---

## 3. Configurar Git y SSH

### 3.1. Configurar Git
1. Instala Git si aún no lo tienes:
   ```bash
   sudo apt update
   sudo apt install git -y
   ```
2. Configura tu usuario y correo:
   ```bash
   git config --global user.name "TuNombre"
   git config --global user.email "tuemail@example.com"
   ```

### 3.2. Generar una clave SSH
1. Genera una clave SSH:
   ```bash
   ssh-keygen -t ed25519 -C "tuemail@example.com"
   ```
   Por defecto, guarda la clave en:
   ```
   /home/<TuUsuario>/.ssh/id_ed25519
   ```
2. Agrega la clave al agente SSH:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. Copia la clave pública:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
4. Ve a GitHub, y en **Settings > SSH and GPG keys**, agrega la clave pública.

### 3.3. Configurar el remoto de Git con SSH
1. Cambia la URL del remoto de tu repositorio:
   ```bash
   git remote set-url origin git@github.com:Teomago/test-proyect.git
   ```
2. Prueba la conexión:
   ```bash
   ssh -T git@github.com
   ```

Deberías ver:
```
Hi Teomago! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 4. Crear un Proyecto

### 4.1. Crear una carpeta para proyectos
1. Navega a tu carpeta de usuario en WSL:
   ```bash
   cd ~
   ```
2. Crea una carpeta llamada `proyectos`:
   ```bash
   mkdir proyectos
   cd proyectos
   ```

### 4.2. Iniciar un proyecto con Git
1. Crea una carpeta para tu proyecto:
   ```bash
   mkdir test-proyect
   cd test-proyect
   ```
2. Inicializa un repositorio Git:
   ```bash
   git init
   ```
3. Agrega un archivo inicial:
   ```bash
   touch README.md
   echo "# Test Project" > README.md
   git add .
   git commit -m "Initial commit"
   ```

4. Conecta el repositorio remoto:
   ```bash
   git remote add origin git@github.com:Teomago/test-proyect.git
   ```
5. Sube los cambios:
   ```bash
   git push -u origin main
   ```

---

## 5. Ejecutar un Servidor de Desarrollo

### 5.1. Crear un proyecto con Next.js y pnpm
1. Crea un proyecto Next.js:
   ```bash
   npx create-next-app@latest my-nextjs-app --use-pnpm
   cd my-nextjs-app
   ```
2. Inicia el servidor de desarrollo:
   ```bash
   pnpm run dev
   ```

3. Desde tu navegador en Windows, accede a:
   ```
   http://localhost:3000
   ```

---

## 6. Acceder a Archivos desde Windows

Puedes acceder a los archivos de WSL desde Windows navegando a:
```
\\wsl.localhost\Ubuntu\home\<TuUsuario>\proyectos
```

### Abrir en Visual Studio Code
1. Instala la extensión **Remote - WSL** en VS Code.
2. Desde WSL, abre el proyecto con:
   ```bash
   code .
   ```

---

¡Con estos pasos tienes tu entorno de desarrollo completamente configurado para trabajar con WSL, Node.js, Git, y Next.js!

# Configuración de MongoDB en WSL y Conexión desde MongoDB Compass

Esta guía detalla los pasos necesarios para instalar, configurar y solucionar problemas de MongoDB en WSL (Windows Subsystem for Linux) y conectarlo con MongoDB Compass en Windows.

---

## **1. Instalación de MongoDB en WSL**
Sigue estos pasos para instalar MongoDB en tu distribución de Linux dentro de WSL:

1. **Actualizar los paquetes del sistema**:
   ```bash
   sudo apt update && sudo apt upgrade
   ```

2. **Instalar herramientas necesarias**:
   ```bash
   sudo apt-get install gnupg curl
   ```

3. **Agregar la clave GPG y el repositorio de MongoDB**:
   ```bash
   curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
   echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
   ```

4. **Instalar MongoDB**:
   ```bash
   sudo apt-get update
   sudo apt-get install -y mongodb-org
   ```

5. **Iniciar y habilitar el servicio de MongoDB**:
   ```bash
   sudo systemctl start mongod
   sudo systemctl enable mongod
   ```

---

## **2. Configuración de MongoDB**
Para permitir conexiones externas y solucionar problemas:

1. **Editar el archivo de configuración `/etc/mongod.conf`**:
   Cambia la configuración de red para que MongoDB acepte conexiones desde cualquier IP:
   ```yaml
   net:
     port: 27017
     bindIp: 0.0.0.0
   ```

2. **Reiniciar MongoDB**:
   ```bash
   sudo systemctl restart mongod
   ```

3. **Solucionar problemas de permisos**:
   Si encuentras errores relacionados con los permisos, ejecuta los siguientes comandos para asegurarte de que MongoDB tiene acceso a sus directorios y archivos importantes:
   ```bash
   sudo chown -R mongodb:mongodb /var/lib/mongodb
   sudo chown mongodb:mongodb /tmp/mongodb-27017.sock
   sudo systemctl restart mongod
   ```

---

## **3. Configuración del Firewall en Windows**
Para permitir que MongoDB sea accesible desde MongoDB Compass en Windows:

1. **Abrir el Firewall de Windows**:
   - Presiona `Win + R`, escribe `firewall.cpl` y presiona Enter.
   - Ve a **"Configuración avanzada"** en la barra lateral izquierda.

2. **Crear una nueva regla de entrada**:
   - Haz clic en **"Reglas de entrada"** y selecciona **"Nueva regla"**.
   - Elige **"Puerto"** como el tipo de regla.
   - Selecciona **TCP** e ingresa el puerto **27017**.
   - Permite la conexión y selecciona los perfiles donde deseas aplicarla (por lo general, "Privada" y "Dominio").
   - Asigna un nombre descriptivo a la regla, por ejemplo: "MongoDB 27017".

3. **Guardar la regla**:
   Ahora, las conexiones a MongoDB en el puerto 27017 serán permitidas por el Firewall de Windows.

---

## **4. Conexión desde MongoDB Compass**
Una vez que MongoDB está configurado y escuchando en todas las interfaces, puedes conectarte desde MongoDB Compass en Windows:

1. **Obtener la IP de WSL**:
   Ejecuta el siguiente comando en tu WSL para obtener la dirección IP:
   ```bash
   hostname -I
   ```

   Por ejemplo, obtendrás una IP como: `172.27.44.19`.

2. **Configurar MongoDB Compass**:
   - Abre MongoDB Compass en Windows.
   - Introduce la URI de conexión:
     ```
     mongodb://<WSL_IP>:27017
     ```
     Reemplaza `<WSL_IP>` con la dirección IP obtenida (por ejemplo, `172.27.44.19`).
   - Haz clic en **Connect** para conectarte a tu instancia de MongoDB.

---

## **5. Recomendaciones de Seguridad**
Si configuraste `bindIp: 0.0.0.0`, MongoDB estará accesible desde todas las interfaces de red. Esto puede ser un riesgo de seguridad si tu máquina está expuesta a redes no confiables. Para proteger tu instancia:

1. **Habilitar la autenticación**:
   Edita el archivo `/etc/mongod.conf` y habilita la autorización:
   ```yaml
   security:
     authorization: enabled
   ```
   Reinicia MongoDB para aplicar los cambios:
   ```bash
   sudo systemctl restart mongod
   ```

2. **Crear un usuario administrador**:
   Conéctate a MongoDB desde WSL con `mongosh`:
   ```bash
   mongosh
   ```
   Cambia a la base de datos `admin` y crea un usuario con permisos de administrador:
   ```javascript
   use admin
   db.createUser({
     user: "admin",
     pwd: "securepassword",
     roles: [ { role: "root", db: "admin" } ]
   });
   ```

3. **Actualizar la conexión en Compass**:
   Usa la URI con credenciales:
   ```
   mongodb://admin:securepassword@<WSL_IP>:27017
   ```

---

## **6. Verificación Final**
- Verifica que MongoDB está corriendo:
  ```bash
  sudo systemctl status mongod
  ```
- Prueba la conexión desde MongoDB Compass y asegúrate de que todo está funcionando correctamente.

---

¡Con esto, tu entorno de MongoDB en WSL está configurado y listo para usarse con MongoDB Compass desde Windows!
