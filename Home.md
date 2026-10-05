# Bienvenido a la Wiki de Clock & Timer ⏱️

**Clock & Timer** es un widget de escritorio flotante, minimalista y perpetuamente visible sobre cualquier aplicación, juego o entorno de trabajo.

Está diseñado siguiendo la **filosofía Unix**: hacer una sola cosa (mostrar el tiempo y avisarte con precisión) y hacerla extraordinariamente bien, sin la pesadez de frameworks basados en Electron ni sobrecostos de memoria.

---

## 📌 Navegación Rápida de la Documentación

| Sección | Descripción |
| :--- | :--- |
| **[📖 Guía de Uso](Guia-de-Uso)** | Conoce el modo Reloj, Temporizador, modo Mini-HUD y control de opacidad. |
| **[⚙️ Configuración (config.ini)](Configuracion-Avanzada)** | Dónde está el archivo, qué opciones existen y cómo funciona la recarga en vivo. |
| **[🔔 Sonidos y Alarma](Sonidos-y-Alarma)** | Temas de sonido sintetizados, cómo probarlos y cómo añadir audios `.wav` propios. |
| **[⌨️ Atajos y Gestos](Atajos-y-Gestos)** | Tabla completa de atajos de teclado y gestos táctiles/ratón. |
| **[⚠️ Buenas Prácticas y Qué NO Hacer](Buenas-Practicas-y-Solucion-de-Problemas)** | Errores comunes a evitar, formatos de audio soportados y soporte Wayland/X11. |
| **[📦 Instalación y Paquetes](Instalacion-y-Compilacion)** | Cómo instalar mediante `.deb`, `.rpm`, `AppImage`, Windows `.exe` o Flatpak. |

---

## 💡 Filosofía de Diseño

1. **Ligereza Absoluta:** Desarrollado nativamente en **Python + PyQt6**. Consume menos de **85 MB de RAM** y menos del **0.2% de CPU**, frente a los 400-800 MB habituales de las herramientas web empaquetadas.
2. **Modelo de Configuración Híbrido:**
   - Para el día a día: un **panel visual integrado** (⚙) para cambiar opacidad, idioma y sonido rápidamente.
   - Para usuarios avanzados y amantes de los *dotfiles*: un archivo estándar **`~/.config/clock-timer/config.ini`** con comentarios explicativos, validación defensiva y **recarga en vivo automática**.
3. **Audio Sin Dependencias Pesadas:** Los tonos de alarma se sintetizan mediante algoritmos matemáticos en tiempo de ejecución. No hay binarios ni librerías pesadas de audio de terceros.
4. **Respeto al Flujo de Trabajo:** La ventana flota (*Always on Top*), no tiene bordes toscos del sistema y recuerda su posición y opacidad entre sesiones.
