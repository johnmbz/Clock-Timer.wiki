# 📖 Guía de Uso de Clock & Timer

Clock & Timer se compone de dos modos principales de visualización (**Reloj** y **Temporizador**), un modo de enfoque compacto (**Mini-HUD**) y controles integrados para opacidad y fijación en pantalla.

---

## 🕒 1. Modo Reloj (*Clock Mode*)

Para acceder al modo reloj, haz clic en la pestaña con el icono `🕒` o pulsa la tecla `Tab`.

### Funcionalidades:
- **Hora precisa:** Muestra horas, minutos y segundos actualizados cada segundo.
- **Alternar Formato 12h / 24h:** Haz clic directamente sobre los números del reloj para alternar instantáneamente entre el formato de 24 horas y el formato de 12 horas con indicador AM/PM.
- **Fecha Completa Localizada:** Justo debajo de la hora verás el día de la semana, día del mes y mes en tu idioma configurado (Español o Inglés).
- **Gesto Dual:** Al igual que en GNOME, puedes hacer clic para cambiar el formato o mantener presionado y arrastrar para mover la ventana flotante.

---

## ⏳ 2. Modo Temporizador (*Timer Mode*)

Para acceder al modo temporizador, haz clic en la pestaña con el icono `⏳` o pulsa `Tab`.

### Botones de Preajuste Rápido:
En la parte superior encontrarás chips rápidos para añadir tiempo con un solo clic:
- `+1m` (1 minuto)
- `+5m` (5 minutos)
- `+15m` (15 minutos)
- `+25m` (Técnica Pomodoro)
- `+1h` (1 hora)

> **Nota:** Puedes hacer clic varias veces para sumar tiempo (por ejemplo, `+5m` y luego `+1m` sumará 6 minutos). Al terminar la cuenta regresiva, el temporizador vuelve a `00:00` y queda limpio para que el siguiente tiempo empiece desde cero.

### Selector de Precisión (Diálogo Modal):
Si necesitas una cantidad exacta de minutos y segundos (por ejemplo, `03:45`):
1. Haz **clic sobre los números del temporizador** (mientras esté detenido).
2. Se abrirá el diálogo modal con tarjetas de paso (*stepper*) para minutos y segundos.
3. Usa las flechas `▲` / `▼` (con repetición automática si las dejas presionadas) o escribe el valor.
4. Pulsa **Aceptar**.

### Controles de Acción:
- `▶` **Iniciar / Reanudar:** Comienza la cuenta regresiva.
- `⏸` **Pausar:** Detiene temporalmente el tiempo transcurrido sin perder los segundos acumulados.
- `↺` **Reiniciar:** Restaura el tiempo inicial configurado para volver a comenzar.
- `🗑` **Borrar:** Restablece inmediatamente el tiempo a `00:00`.

---

## ↙️ 3. Modo Mini-HUD (*Focus Mode*)

El **Modo Mini-HUD** convierte el widget en una tira horizontal ultra-compacta (**230 x 92 px**) pensada para no estorbar en la esquina de la pantalla mientras programas, juegas o estudias.

### Cómo activarlo:
- Pulsa el botón `↙` en la cabecera (junto al botón de cerrar `✕`).
- O pulsa la tecla `M` (Mini) o `F` (Focus) en tu teclado.

### Características del Mini-HUD:
- **Animación Fluida:** Transición de morfología geométrica paralela (*OutCubic*) con desvanecimiento de controles inspirada en macOS y Ubuntu.
- **Preservación de Posición:** No brinca al centro de la pantalla; respeta y calcula los límites del monitor.
- **Controles Esenciales:** Muestra los dígitos grandes, el botón circular de Iniciar/Pausar y el botón circular de Reiniciar.

---

## 📌 4. Modo Siempre al Frente (*Always on Top*)

- El botón con el icono de chincheta (`📌`) fija la ventana sobre todas las demás aplicaciones.
- **Activado:** La ventana permanece perpetuamente por encima de navegadores, editores de código e incluso aplicaciones a pantalla completa.
- **Desactivado:** La ventana se comporta como una aplicación de escritorio estándar.

---

## 🎚️ 5. Control de Opacidad y Transparencia

Puedes ajustar la transparencia de la ventana para ver el código o el contenido que esté detrás:
1. **Con el Panel de Ajustes (⚙):**
   - Mueve la barra deslizante entre el **30%** y el **100%**.
   - O pulsa los botones de salto rápido: `50%`, `75%` o `100%`.
2. **Con la Rueda del Ratón (*Mouse Wheel*):**
   - Gira la rueda del mouse en cualquier espacio libre de la ventana para subir o bajar la opacidad al vuelo en pasos de 5%.
   - El nivel elegido se guarda automáticamente en `config.ini` y se restaura la próxima vez que abras la aplicación.
