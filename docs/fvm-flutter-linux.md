# Guía de Gestión de Versiones de Flutter en Linux

Esta guía describe cómo instalar y configurar **FVM (Flutter Version Management)** en Linux para gestionar múltiples versiones de Flutter en paralelo por proyecto, e incluye el **método manual con Git** como alternativa de respaldo.

---

## Parte 1: Método Recomendado con FVM

FVM permite aislar cada versión de Flutter por proyecto sin depender de cambios globales con Git ni permisos de administrador (`sudo`).

### 1. Instalar FVM en Linux

Ejecuta el script oficial de instalación en tu terminal para instalar FVM como ejecutable independiente (evitando conflictos de dependencias con Dart):

```bash
curl -fsSL https://fvm.app/install.sh | bash
```

Al finalizar, agrega la ruta de FVM a tu archivo de configuración de shell (`~/.bashrc` o `~/.zshrc`) si no se añadió automáticamente, y reinicia tu terminal:

```bash
export PATH="$HOME/fvm/bin:$PATH"
```

### 2. Instalar las versiones de Flutter necesarias

FVM descarga y almacena cada SDK de Flutter de forma aislada en una caché local (`$HOME/fvm/versions`). Para instalar una versión específica y la última versión estable:

```bash
# Instalar una versión específica
fvm install 3.38.0

# Instalar la última versión estable
fvm install stable
```

Comandos útiles de consulta:

* Ver todas las versiones disponibles para descarga: `fvm releases`
* Ver las versiones ya instaladas en tu equipo: `fvm list`


### 3. Configurar la versión en tus proyectos

Entra a la carpeta raíz de tu proyecto y fija la versión exacta que deseas utilizar:

```bash
cd /ruta/de/tu/proyecto
fvm use 3.38.0
```

Este comando genera un archivo de configuración `.fvmrc` y crea un enlace simbólico oculto en `.fvm/flutter_sdk` apuntando a esa versión.

> **Recomendación de Git:** Agrega `.fvm/` a tu archivo `.gitignore` para evitar subir el enlace simbólico local al repositorio.

Si deseas definir una versión predeterminada para todo el sistema cuando trabajes fuera de un proyecto configurado:

```bash
fvm global stable
```

### 4. Flujo de trabajo diario

Dentro de un proyecto configurado con FVM, antepón `fvm` a tus comandos habituales de Flutter y Dart:

* `fvm flutter pub get`
* `fvm flutter run`
* `fvm flutter build apk`
* `fvm dart analyze`

### 5. Configurar tu editor de código (IDE)

Para que el autocompletado, el análisis estático y la ejecución utilicen la versión asignada por FVM, configura la ruta del SDK en tu editor:

#### Visual Studio Code
Crea o edita el archivo `.vscode/settings.json` en la raíz de tu proyecto y agrega lo siguiente:

```json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk",
  "search.exclude": { "**/.fvm": true },
  "files.watcherExclude": { "**/.fvm": true }
}
```

#### Android Studio / IntelliJ
1. Abre **Settings** (o **Preferences**).
2. Ve a **Languages & Frameworks > Flutter**.
3. En el campo **Flutter SDK path**, selecciona la ruta absoluta hacia `.fvm/flutter_sdk` dentro de la carpeta de tu proyecto.

---

## Parte 2: Método Alternativo de Respaldo (Git Checkout Manual)

Si necesitas cambiar la versión global de una instalación existente sin usar FVM, puedes hacerlo directamente desde el repositorio Git donde reside el SDK.

### 1. Ubicar la carpeta raíz de Flutter
A menudo `/usr/bin/flutter` es un enlace simbólico (*symlink*). Para entrar directamente a la carpeta raíz real de tu instalación:

```bash
cd $(dirname $(readlink -f $(which flutter)))/..
```
*(Si `/usr/bin/flutter` ya es tu directorio raíz, entra con `cd /usr/bin/flutter`).*

### 2. Actualizar etiquetas de versiones
Descarga los últimos registros y *tags* desde el repositorio oficial sin alterar tus archivos locales:

```bash
git fetch --tags
```

### 3. Cambiar a la versión deseada
Filtra las versiones disponibles para confirmar el número exacto de etiqueta:

```bash
git tag | grep "3.38"
```

Cambia a la versión requerida mediante `checkout`:

```bash
git checkout 3.38.0
```
*(Nota: Si el SDK está ubicado en un directorio del sistema como `/usr/bin` o `/opt`, deberás anteponer `sudo` a los comandos de `git` y `flutter`).*

### 4. Sincronizar binarios y herramientas del SDK
Ejecuta el comando de versión para que Flutter descargue automáticamente el motor de Dart y las dependencias correspondientes a esa etiqueta:

```bash
flutter --version
```
