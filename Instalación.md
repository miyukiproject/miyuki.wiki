## 🛠️ Tutorial de instalación para estudiantes de PdeP 

### 📋 Requisitos previos

Antes de comenzar, aseguráte de tener instalado Docker:

- **Windows / Linux / macOS:** Podés descargar e instalar [Docker Desktop](https://docs.docker.com/get-started/get-docker/).
- **Linux:** Alternativamente, podés instalar únicamente el [motor de Docker](https://docs.docker.com/engine/install/).

---

### ⚠️ **Importante** ⚠️

Si estás usando Docker Desktop, **debés tenerlo abierto**:
- Al ejecutar el instalador de Miyuki.
- Cada vez que quieras usar Miyuki.

![Docker abierto](https://github.com/user-attachments/assets/327d19a2-b2ce-4862-8bee-d4789283c737)

---

### Windows / [Video](https://www.youtube.com/watch?si=BI1ntWTQXffnSU1e&v=CbUZsOjp4BQ&feature=youtu.be)

  1. Ingresá al [último release de Miyuki](https://github.com/flbulgarelli/miyuki/releases) y descargá el archivo `MiyukiInstaller.exe`.
  2. Con Docker Desktop abierto, hacé doble click en el archivo descargado. Este instalará Miyuki, una vez que termine se abrirá la aplicación.

  > [!IMPORTANT]
  En Windows, es posible que el sistema muestre una advertencia de seguridad por tratarse de un archivo `.exe`. Aceptá los permisos para continuar con la instalación.
  ![Permitir ejecución](https://github.com/user-attachments/assets/c6bb92b4-1dbb-47e6-8164-c830a95110f7)

### Linux / [Video](https://www.youtube.com/watch?v=PAgZ9f_FK1U)
  1. Ingresá al [último release de Miyuki](https://github.com/flbulgarelli/miyuki/releases) y descargá el archivo `miyuki_{version}_amd64.deb`.
  2. Con Docker Desktop abierto (o Docker Engine corriendo), ejecutá el siguiente comando `sudo dpkg -i ./miyuki.deb` en donde hayas descargado el archivo `.deb`.
  3. Una vez el comando haya terminado, podés ejecutar el comando `miyuki` para abrir la aplicación o usar el menú de aplicaciones que tu distribución provea.

### macOS
  Dependiendo de la arquitectura de tu procesador descargá la version que corresponda. En "Acerca de esta Mac" podés consultar tu procesador:

  * Si es Intel -> [Descarga x64](https://drive.google.com/file/d/14XgpkVs2uGECCOKo6yF4G9jm-1R-wZSW/view?usp=sharing)
  * Si es Apple M1/M2/M3 o alguna de sus variantes -> [Descarga ARM](https://drive.google.com/file/d/1bGKkgXqsjPFgOmBizmegDywsqiXam4bl/view?usp=sharing)

  1. Una vez descargado el archivo `.zip`, extraélo.
  2. En el mismo directorio donde extrajiste el `.zip`, ejecutá el comando `xattr -d com.apple.quarantine Miyuki.app`
  3. Finalmente para abrir la app ejecutá `open Miyuki.app`

---

### 🏗️ Contenedores

Al ejecutar el instalador, se descargarán varias imágenes de Docker y se configurarán automáticamente los contenedores necesarios.  
Este proceso puede tardar unos minutos ⏳ la primera vez que se realiza.

Una vez finalizado correctamente, deberías poder visualizar todos los contenedores activos:

![Contenedores](https://github.com/user-attachments/assets/596f50c0-9add-4d53-97a0-896814aa85bf)

---

### 💬 Canal de dudas

Si tenés dudas o problemas durante la instalación, podés consultar en el canal de Discord:  
🔗 [Canal de dudas en Discord](https://discord.com/invite/Ak4ee7fcSM)