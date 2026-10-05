# ⚙️ Configuración Avanzada (`config.ini`)

Desde la versión **v1.4.0**, Clock & Timer adopta un **modelo de configuración híbrido**:
1. Una **interfaz visual** accesible desde el botón de ajustes (`⚙`) para los cambios cotidianos.
2. Un **archivo de configuración estándar INI**, editable a mano, ubicado en el directorio de configuración del sistema de acuerdo con los estándares XDG.

Ambos mecanismos editan **la misma fuente de verdad**. Si cambias algo en la ventana se guarda en el archivo, y si editas el archivo con tu editor de texto favorito (Neovim, VSCode, Micro, Nano), **la aplicación se actualiza en vivo al instante**.

---

## 📍 Rutas del Archivo de Configuración

| Plataforma | Ubicación del archivo `config.ini` |
| :--- | :--- |
| **Linux (Nativo / .deb / .rpm / AppImage)** | `~/.config/clock-timer/config.ini` |
| **Linux (Flatpak)** | `~/.var/app/io.github.JohnmaDev.Clock-Timer/config/clock-timer/config.ini` |
| **Windows** | `%LOCALAPPDATA%\clock-timer\config.ini` *(ej. C:\Users\TuUsuario\AppData\Local\clock-timer\config.ini)* |

> 💡 **Acceso Directo:** Puedes abrir este archivo directamente haciendo clic en el botón de tres puntos (`…`) que aparece en el panel de ajustes (`⚙`) junto al selector de sonido.

---

## 🔄 Recarga en Vivo (*Live Reload*)

Clock & Timer utiliza `QFileSystemWatcher` para supervisar el archivo en disco. 
- Puedes abrir `config.ini` en tu terminal o editor, cambiar valores (por ejemplo, cambiar de `chime` a `bell` o modificar la opacidad de `100` a `65`), guardar el archivo (`:w` o `Ctrl+S`), y la ventana flotante aplicará el cambio en pantalla inmediatamente **sin necesidad de reiniciar la aplicación**.
- La escritura desde la app es atómica (escribe un temporal y usa `os.replace`), garantizando que el archivo nunca se corrompa ante cortes de energía o cierres inesperados.

---

## 📑 Estructura Completa y Opciones Disponibles

Este es el contenido por defecto generado por la aplicación:

```ini
# Clock & Timer configuration
#
# This file is read on startup and reloaded automatically when it changes.
# The settings panel (gear icon) edits this same file.
# Invalid values are ignored and replaced by their defaults.

[general]
# Interface language: es | en
language = es

# Window opacity in percent (30-100)
opacity = 100

[alarm]
# Sound played when the timer ends:
# chime | bell | digital | soft | system | none | custom
sound = chime

# Alarm volume in percent (0-100)
volume = 80

# How long the alarm lasts (flashing + repeated sound), in seconds (1-60)
duration = 5

# Absolute path to your own .wav file, used when sound = custom
# Example: custom_sound = /home/user/Music/gong.wav
custom_sound = 
```

---

## 🔍 Detalle de Claves y Parámetros

### Sección `[general]`

| Clave | Tipo | Valores Permitidos | Predeterminado | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `language` | Texto | `es`, `en` | `es` | Idioma de la interfaz de usuario. Al cambiarlo, todas las etiquetas y mensajes se traducen en vivo. |
| `opacity` | Entero | `30` a `100` | `100` | Nivel de opacidad de la ventana en porcentaje. Si pones un valor inferior a 30 o superior a 100, la app lo ignorará y usará el valor seguro por defecto. |

---

### Sección `[alarm]`

| Clave | Tipo | Valores Permitidos | Predeterminado | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sound` | Texto | `chime`, `bell`, `digital`, `soft`, `system`, `none`, `custom` | `chime` | Tono de alarma al finalizar el temporizador. Consulta [Sonidos y Alarma](Sonidos-y-Alarma) para conocer cada tono. |
| `volume` | Entero | `0` a `100` | `80` | Volumen del sonido de alarma en porcentaje. |
| `duration` | Entero | `1` a `60` | `5` | Duración máxima de la alarma (parpadeo visual y repetición del sonido) en segundos. |
| `custom_sound`| Ruta | Ruta absoluta a un archivo `.wav` | *vacío* | Ruta en tu disco duro al audio personalizado que se reproducirá si `sound = custom`. |

---

## 🛠️ Variable de Entorno: `CLOCK_TIMER_CONFIG`

Si deseas usar un archivo de configuración alternativo (por ejemplo, para pruebas, scripts de automatización o perfiles personalizados):

```bash
CLOCK_TIMER_CONFIG=/ruta/a/mi_configuracion.ini python3 main.py
```
O con el binario / AppImage:
```bash
CLOCK_TIMER_CONFIG=~/mis_dotfiles/clock.ini ./Clock-Timer-Linux-x86_64
```
Si la variable está definida, la aplicación utilizará esa ruta ignorando la carpeta estándar.
