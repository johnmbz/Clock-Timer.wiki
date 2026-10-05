# ⚠️ Buenas Prácticas y Qué NO Hacer

Para mantener la aplicación funcionando de forma óptima, rápida y estable, ten en cuenta las siguientes recomendaciones técnicas y de configuración.

---

## 🚫 Qué NO se debe hacer

### 1. ❌ NO uses formatos comprimidos (.mp3, .ogg, .flac) en `custom_sound`
- **Por qué:** El motor de audio de bajo retardo utilizado por la aplicación (`QSoundEffect`) está diseñado para reproducir sonidos de alerta inmediatos con latencia cero y decodificación directa en memoria. Solo admite audio en formato **WAV estándar (PCM no comprimido)**.
- **Qué hacer en su lugar:** Si tienes un archivo en MP3 u otro formato, conviértelo a WAV fácilmente con `ffmpeg` en una sola línea de terminal:
  ```bash
  ffmpeg -i mi_audio.mp3 -acodec pcm_s16le -ar 44100 -ac 2 mi_audio.wav
  ```

---

### 2. ❌ NO fuerces valores fuera de rango o corruptos en `config.ini`
- **Por qué:** Si escribes `opacity = 9999` o `sound = guitarra_electrica`, Clock & Timer cuenta con un validador defensivo en `app/config.py` que detectará el valor anómalo y lo sustituirá automáticamente por el valor predeterminado seguro (`opacity = 100` o `sound = chime`).
- **Qué hacer en su lugar:** Consulta la tabla de [Configuración Avanzada](Configuracion-Avanzada) para asegurarte de utilizar rangos válidos (Opacidad: `30` a `100`; Volumen: `0` a `100`; Duración: `1` a `60`).

---

### 3. ❌ NO desactives XWayland si usas escritorios Wayland (GNOME / Mutter)
- **Por qué:** Por diseño de seguridad del protocolo Wayland puro, los compositores modernos (como Mutter en Ubuntu/Fedora) no permiten que aplicaciones de usuario estándar utilicen la propiedad `WindowStaysOnTopHint` ni decidan arbitrariamente su posición en pantalla en coordenadas absolutas.
- **Qué hace Clock & Timer:** En `main.py`, la aplicación detecta sesiones Wayland y establece automáticamente `QT_QPA_PLATFORM="xcb;wayland"`. Esto permite que la ventana se ejecute mediante la capa XWayland nativa, logrando que el modo "Siempre al frente" y el reposicionamiento funcionen a la perfección sin bloquear el sistema.

---

### 4. ❌ NO uses `kill -9` de forma rutinaria para cerrar la app
- **Por qué:** Al salir normalmente (pulsando `✕`, la tecla `Escape` o "Salir" desde el System Tray), la aplicación dispara una señal `aboutToQuit` que asegura que cualquier ajuste pendiente en el buffer de memoria se vuelque (*flush*) al archivo `config.ini`. Con `kill -9`, si acababas de mover el slider de opacidad un instante antes, ese último valor podría no guardarse en disco.

---

## 🔧 Solución de Problemas Comunes

### 1. No escucho el sonido de alarma cuando termina el temporizador
1. **Comprueba el tema de sonido:** Abre los ajustes (`⚙`) y verifica que no esté seleccionada la opción **Silencio**.
2. **Prueba el audio:** Pulsa el botón `▶` en los ajustes para escuchar una muestra.
3. **Verifica el volumen del sistema:** Asegúrate de que el volumen de tu sistema o el canal multimedia de tu escritorio no esté silenciado.
4. **Si usas Flatpak:** Asegúrate de tener los permisos de PulseAudio/PipeWire activos (el manifiesto oficial de Clock & Timer ya incluye `--socket=pulseaudio`).

### 2. Los números se ven recortados en pantallas con escalado HiDPI fraccional
Clock & Timer incluye un sistema de redimensionamiento proporcional automático de tipografía (`resizeEvent`). Si por alguna razón notas los números muy grandes o apretados:
- Agranda ligeramente la ventana arrastrando desde cualquier borde exterior.
- La aplicación recalculará al instante el tamaño de fuente óptimo para los dígitos.

### 3. ¿Dónde se guardan los archivos generados y cómo los limpio?
- **Configuración:** `~/.config/clock-timer/config.ini`
- **Sonidos generados en caché:** `~/.cache/clock-timer/sounds/`
Si alguna vez deseas restablecer todo a su estado de fábrica como el primer día, solo debes borrar esas dos carpetas:
```bash
rm -rf ~/.config/clock-timer ~/.cache/clock-timer
```
La aplicación las recreará limpias y perfectas la próxima vez que se inicie.
