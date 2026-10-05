# 🔔 Temas de Sonidos y Alarma

Una de las grandes novedades de la versión **v1.4.0** es la capacidad de elegir qué sonido escuchar cuando tu cuenta regresiva llega a cero.

---

## 🎵 Filosofía: Síntesis en Python Puro

Para no engordar la aplicación con archivos de audio binarios (.mp3, .wav) ni acarrear problemas de licencias en repositorios o empaquetados como Flathub, **los sonidos de Clock & Timer se sintetizan matemáticamente en tiempo de ejecución**.

- Al ejecutarse por primera vez, la aplicación calcula las formas de onda (senoidales, parciales armónicos inarmónicos y curvas de decaimiento exponencial) y genera archivos `.wav` de 16-bit PCM en tu directorio de caché de usuario:
  - En Linux: `~/.cache/clock-timer/sounds/`
- La generación toma menos de 0.2 segundos por sonido y se reutiliza en las siguientes ejecuciones.

---

## 🔊 Temas de Sonido Disponibles

| Identificador | Nombre en la App | Estilo y Descripción Acústica |
| :--- | :--- | :--- |
| `chime` *(Default)* | **Campanilla** | Acorde cristalino descendente de dos notas (Mi6 → Do6) con decaimiento natural estilo *ding-dong*. Suave pero muy distinguible. |
| `bell` | **Campana** | Sonido de campana acústica profunda con 8 parciales inarmónicos (*hum, prime, tierce, quint, nominal*). Ideal si necesitas un aviso contundente. |
| `digital` | **Digital** | Cuatro pitidos rápidos de onda cuadrada suavizada seguidos de una pausa. Evoca a los relojes deportivos y despertadores digitales clásicos. |
| `soft` | **Suave** | Arpegio ascendente de 4 notas de ataque percusivo y decaimiento rápido, estilo marimba o xilófono cálido. Muy relajante para sesiones de estudio. |
| `system` | **Beep del sistema** | El pitido del sistema nativo (`QApplication.beep()`) sin depender de subsistemas de audio multimedia. |
| `none` | **Silencio** | No reproduce ningún sonido. La alarma consiste únicamente en el parpadeo visual del reloj en color fucsia/rojo. |
| `custom` | **Personalizado** | Te permite indicar en `config.ini` la ruta absoluta a cualquier archivo `.wav` que tengas en tu computadora. |

---

## 🎧 Preescucha y Selección Rápida

1. Abre el panel de **Ajustes** pulsando el icono del engranaje (`⚙`).
2. En la fila **Sonido** (`🔔 Sonido:`), abre el menú desplegable y selecciona el tema que prefieras.
3. Pulsa el botón `▶` situado a la derecha del selector para escuchar una muestra inmediata del sonido con el volumen configurado.

---

## 📁 Cómo Usar tu Propio Sonido (`custom_sound`)

Si deseas que al terminar suene un sonido propio (por ejemplo, el sonido de subida de nivel de un videojuego, un gong tibetano o una voz grabada):

1. Abre tu archivo `config.ini` (o pulsa el botón `…` en los ajustes de la app).
2. En la sección `[alarm]`, configura:
   ```ini
   [alarm]
   sound = custom
   custom_sound = /home/tu_usuario/Musica/mi_alarma.wav
   ```
3. Guarda el archivo.
4. Al guardarlo, verás que en el panel de la aplicación la opción **Personalizado (.wav)** queda seleccionada automáticamente. Puedes pulsar `▶` para comprobar que se escuche correctamente.

> ⚠️ **Requisito Técnico:** El archivo debe estar en formato **WAV estándar (PCM)**. Formatos como MP3, OGG o FLAC no son compatibles directamente con el motor nativo de `QSoundEffect`.

---

## ⏱️ Control de Duración y Repetición

En `config.ini`:
- `duration`: Número de segundos que dura la alarma activa (parpadeo visual y bucle de audio). El valor por defecto es `5` segundos.
- Al cumplirse ese tiempo, el parpadeo se detiene solo y el sonido termina suavemente su última repetición.
- Si pulsas el botón de pausa o reinicio mientras la alarma está sonando, **el sonido se silencia de inmediato**.
