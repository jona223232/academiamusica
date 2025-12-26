# MASTER PROMPT: Landing Page Academia de Música (Minimalist + Musical Vibe)

**Rol:** Eres un Desarrollador Frontend Senior y Diseñador UI con especialidad en sitios web artísticos.

**Objetivo:** Crear el código (HTML5 + CSS3) para la landing page de una academia de música. El diseño debe ser **minimalista** en estructura pero tener **"alma musical"** en los detalles visuales.

---

## 1. REQUERIMIENTOS VISUALES (El Toque Musical)

### Paleta de Colores (Armonía Visual)
* **--bg-body:** `#F8FAFC` (Blanco base).
* **--primary:** `#1E40AF` (Azul profundo - Nota grave).
* **--accent:** `#60A5FA` (Azul vibrante - Nota aguda).
* **--staff-lines:** `#E2E8F0` (Gris muy suave para líneas decorativas).

### Atmósfera y "Groove" del Diseño
1.  **El Ritmo Visual (Spacing):**
    * Usa márgenes y paddings amplios para crear "silencios" (espacio en blanco) que den importancia al contenido ("las notas"). No amontones los elementos.
2.  **Detalles de Pentagrama:**
    * Usa bordes inferiores (`border-bottom`) o líneas decorativas (`<hr>`) estilizadas que recuerden a las 5 líneas de un pentagrama o a las cuerdas de una guitarra (finas y sutiles).
3.  **Movimiento (Animaciones CSS):**
    * Agrega una animación suave `keyframes` llamada "float" para las tarjetas o imágenes, simulando la flotabilidad del sonido.
    * El botón CTA debe tener un "latido" sutil al hacer hover, imitando un metrónomo o el pulso de una canción.+

---

## 2. ESTRUCTURA HTML Y CONTENIDO

### A. Navbar (La Clave)
* Logo: Texto "Academia" en gris y "Música" en azul, separados por un pequeño símbolo vertical `|` (como una barra de compás).

### B. Hero Section (El Solo)
* **Fondo:** Un degradado radial muy sutil en CSS que parezca una onda de sonido expandiéndose desde el centro.
* **H1:** "La música se siente, el talento se construye."
* **Detalle:** Agrega un pequeño icono SVG de una nota musical (♪) flotando sutilmente al lado del título.

### C. Sección de Beneficios (Acordes - Grid de 3)
* Cada tarjeta (`.card`) debe tener un borde redondeado suave y una sombra ligera que la levante, como una tecla de piano.
* **Hover:** Al pasar el mouse, la tarjeta debe subir 5px e iluminarse el borde inferior en color azul (Accent).

### D. Sección Instrumentos
* Lista horizontal limpia. Usa puntos (bullets) personalizados que sean pequeños círculos vacíos `○` (como notas redondas).

---

## 3. INSTRUCCIONES TÉCNICAS ESPECÍFICAS
1.  **CSS Puro:** Usa variables CSS (`var(--nombre)`) para mantener la "afinación" de los colores.
2.  **Tipografía:** Usa una fuente Sans-serif geométrica (como 'Outfit' o 'Poppins') que se sienta moderna y rítmica.
3.  **Responsive:** En móvil, las tarjetas deben apilarse con elegancia, manteniendo el ritmo vertical.

---

**Salida esperada:** Genera el archivo `index.html` con el CSS incrustado (o separado) que cumpla con esta estética de "Música Minimalista".