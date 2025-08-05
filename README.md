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