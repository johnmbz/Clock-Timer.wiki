# ⌨️ Atajos de Teclado y Gestos de Ratón

Clock & Timer está optimizado para operarse de forma veloz sin requerir menús engorrosos.

---

## ⌨️ Atajos de Teclado Globales

Cuando la ventana tiene el foco, puedes usar los siguientes atajos de teclado:

| Tecla | Acción | Detalle |
| :--- | :--- | :--- |
| `Space` *(Barra Espaciadora)* | **Iniciar / Pausar Temporizador** | Si te encuentras en la vista de temporizador, arranca la cuenta regresiva o la pausa al instante. |
| `Tab` | **Alternar Reloj ↔ Temporizador** | Cambia de vista entre el reloj digital y el temporizador sin usar el ratón. |
| `M` o `F` | **Alternar Modo Mini-HUD** | `M` (*Mini*) o `F` (*Focus*) conmuta entre la vista completa del widget y la tira compacta horizontal de 230x92 px. |
| `Escape` | **Cerrar Aplicación** | Sale de la aplicación limpiamente, guardando la configuración pendiente. |

---

## 🖱️ Gestos y Acciones con el Ratón

### 1. Arrastre Fluido de la Ventana (*Window Dragging*)
- **Desde la Cabecera:** Haz clic y mantén presionado en la barra superior oscura para mover la ventana por la pantalla.
- **Gesto Dual estilo GNOME:** También puedes hacer clic y arrastrar directamente desde **las pestañas (`🕒` / `⏳`)** o desde **los números del reloj/temporizador**. Si haces un clic rápido se activa la función (cambiar 12/24h o abrir diálogo); si arrastras más de 4 píxeles, la ventana se desplaza contigo.
- **Compatibilidad Wayland:** En entornos Wayland modernos, el arrastre se delega a `startSystemMove` de Qt para que el gestor de ventanas del sistema mueva la ventana con aceleración de hardware.

### 2. Redimensionamiento desde los 4 Bordes
- No dependes exclusivamente de un pequeño tirador en la esquina:
  - Acerca el cursor a **cualquiera de los 4 bordes** (superior, inferior, izquierdo, derecho).
  - El cursor cambiará automáticamente al icono de redimensionamiento bidireccional (`↔` o `↕`).
  - Arrastra para darle el ancho o alto exacto que desees (dimensiones mínimas: 235 x 210 px en modo normal; 200 x 80 px en Mini-HUD).
- Si lo prefieres, también cuentas con el clásico indicador **SizeGrip** en la esquina inferior derecha.

### 3. Ajuste de Opacidad con la Rueda (*Mouse Wheel*)
- Coloca el cursor en cualquier zona de la ventana y **gira la rueda del ratón**:
  - Hacia arriba: Aumenta la opacidad (más sólido).
  - Hacia abajo: Reduce la opacidad (más transparente, hasta un mínimo del 30%).
- La ventana actualiza su transparencia al vuelo y guarda el nuevo nivel de forma diferida en `config.ini`.

---

## 📌 Bandeja del Sistema (*System Tray*)

Si minimizas la ventana o haces clic en el icono residente de la barra de tareas (junto al reloj del sistema):
- **Clic Izquierdo:** Muestra u oculta la ventana rápidamente.
- **Clic Derecho:** Despliega un menú contextual para ir directo al modo Reloj, al modo Temporizador o Salir de la aplicación.
