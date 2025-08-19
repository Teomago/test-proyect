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