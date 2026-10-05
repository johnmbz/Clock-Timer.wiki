# 📦 Instalación y Compilación de Clock & Timer

Clock & Timer se distribuye de múltiples formas para adaptarse a cualquier distribución Linux y a Windows.

---

## 🐧 1. Ejecutar desde el Código Fuente (Recomendado para Desarrolladores)

El proyecto incluye el script inteligente `run.sh` que se encarga automáticamente de crear el entorno virtual `.venv`, instalar las dependencias exactas de PyQt6 y lanzar la app:

```bash
# 1. Clonar el repositorio
git clone https://github.com/JohnmaDev/Clock-Timer.git
cd Clock-Timer

# 2. Dar permisos y ejecutar el script inteligente
chmod +x run.sh
./run.sh
```

> **Autocuración en Ubuntu 26.04 / Python 3.14:** `run.sh` detecta si el sistema operativo actualizó su versión base de Python y reconstruye el entorno `.venv` automáticamente sin que tengas que intervenir.

---

## 📦 2. Paquetes Precompilados (Descargas Oficiales)

En la sección de [Releases de GitHub](https://github.com/JohnmaDev/Clock-Timer/releases) encontrarás instaladores listos para usar en cada versión:

### 🔹 Ubuntu / Debian (`.deb`)
Descarga el archivo `.deb` e instálalo con tu gestor favorito o desde la terminal:
```bash
sudo dpkg -i Clock-Timer-*-amd64.deb
```

### 🔹 Fedora / RHEL (`.rpm`)
```bash
sudo rpm -i Clock-Timer-*.rpm
```

### 🔹 Universal Linux (`.AppImage`)
Funciona en cualquier distribución moderna sin necesidad de instalación:
```bash
chmod +x Clock-Timer-*-x86_64.AppImage
./Clock-Timer-*-x86_64.AppImage
```

### 🔹 Binario Independiente para Linux
Un binario ELF x86_64 compilado con PyInstaller listo para ejecutarse directamente sin requerir Python en el sistema.

### 🔹 Windows (`.exe`)
Descarga `Clock & Timer.exe`. Es un ejecutable autónomo y portable que no requiere instalación previa ni dependencias externas.

---

## 🛡️ 3. Flatpak

Clock & Timer cuenta con un manifiesto oficial [io.github.JohnmaDev.Clock-Timer.yaml](https://github.com/JohnmaDev/Clock-Timer/blob/main/io.github.JohnmaDev.Clock-Timer.yaml) basado en el runtime KDE / PyQt6.

Para compilar e instalar el Flatpak localmente:
```bash
flatpak-builder --user --install --force-clean build-dir io.github.JohnmaDev.Clock-Timer.yaml
flatpak run io.github.JohnmaDev.Clock-Timer
```
