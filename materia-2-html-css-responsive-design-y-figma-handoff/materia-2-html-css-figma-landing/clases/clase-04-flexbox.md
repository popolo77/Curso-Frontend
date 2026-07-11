### 📐 Clase 4: Layout con Flexbox y Maquetación Elástica

#### 🎯 Objetivos de la clase

* Comprender la lógica de contenedores (`Flex Container`) y elementos hijos (`Flex Items`) para el desarrollo de interfaces dinámicas.
* Dominar la manipulación de los ejes de alineación: Eje Principal (`Main Axis`) y Eje Secundario (`Cross Axis`).
* Implementar maquetación flexible en tres componentes clave de la landing page de *Uber Tracker*: Barra de navegación (`Navbar`), Sistema de tarjetas corporativas (`Cards`) y la Sección de bienvenida (`Hero`).
* Controlar la anulación de herencia de alineación en elementos flexibles individuales mediante la propiedad `align-self`.

---

#### 1. 📦 Activación del Modelo Flexbox y Manejo de Ejes

Al declarar la propiedad `display: flex;` sobre una caja contenedora, el navegador altera instantáneamente el flujo nativo de renderizado. Los elementos hijos directos se transforman en **Flex Items** y se activa un sistema invisible biejal:

* ↔️ **Eje Principal (Main Axis):** Determina la dirección primaria en la que se despliegan los elementos. Por defecto, corre de izquierda a derecha de forma horizontal (`flex-direction: row`). Su distribución espacial se controla mediante la propiedad `justify-content`.
* ↕️ **Eje Secundario (Cross Axis):** Corre de forma perpendicular cruzando al eje principal (por defecto, de arriba hacia abajo verticalmente). La alineación de los elementos sobre este eje se controla mediante la propiedad `align-items`.

---

#### 2. 🧭 Maquetación del Encabezado (Navbar) y Distribución Espacial

Para separar el isotipo/título de la barra de menú de navegación y enviarlos a los extremos opuestos de la pantalla, se aplicaron reglas de Flexbox en la etiqueta contenedora del `header`:

```css
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: var(--color-principal);
    color: var(--color-tarjeta);
    padding: 20px;
}

```

* **`justify-content: space-between;`** ↔️ Agarra todo el espacio en blanco sobrante del contenedor y lo inyecta en el medio de los elementos hijos, empujando al título hacia el extremo izquierdo y al elemento `<nav>` hacia el extremo derecho.
* **`align-items: center;`** ↕️ Nivela el título y el menú verticalmente sobre el eje secundario, garantizando que queden perfectamente centrados a la misma altura, sin importar las diferencias de tamaño de tipografía.

---

#### 3. 🛠️ Optimización de Listas Navideñas y Enlaces Limpios

Para lograr que los enlaces del menú de navegación dejen de apilarse como una lista vertical común, se activó Flexbox sobre la etiqueta madre directa de los ítems: la lista desordenada `<ul>`. Además, se eliminó la decoración nativa del navegador:

```css
header nav ul {
    display: flex;
    gap: 20px;
    list-style: none;
}

header nav a {
    text-decoration: none;
}

```

* **`gap: 20px;`** 📐 Propiedad elástica que introduce una separación exacta y uniforme de 20 píxeles de espacio libre únicamente *entre* los elementos hijos (`<li>`), previniendo desbordamientos y eliminando la necesidad de aplicar márgenes individuales (`margin-right`).
* **`list-style: none;`** 📋 Elimina de raíz las viñetas o puntitos negros por defecto que traen las listas `<ul>`.
* **`text-decoration: none;`** 🎨 Quita el subrayado azul nativo de las etiquetas de hipervínculo (`<a>`), permitiendo una estética tipográfica limpia y profesional.

---

#### 4. 📇 Estructuración del Sistema de Tarjetas (Cards) de Beneficios

Para el bloque de funcionalidades de *Uber Tracker*, se seleccionó la lista `<ul>` interna de la sección `#beneficios` para desplegar las tarjetas de forma horizontal, mientras que a los elementos hijos `<li>` se les aplicaron reglas del modelo de caja para darles volumen visual:

```css
#beneficios ul {
    display: flex;
    gap: 20px;
    list-style: none;
}

#beneficios li {
    background-color: var(--color-tarjeta);
    padding: 20px;
    border-radius: 8px;
}

#beneficios h2 {
    text-align: center;
}

```

* **`background-color: var(--color-tarjeta);`** 🎨 Aplica el color blanco centralizado en las variables a cada tarjeta individual, logrando contraste contra el fondo gris.
* **`padding: 20px;`** 📐 Genera una cámara de aire interna de 20 píxeles para que los textos no colisionen con los bordes físicos de la tarjeta.
* **`border-radius: 8px;`** ↪️ Redondea las esquinas de las tarjetas suavizando los vértices rígidos a nivel estético.

---

#### 5. 🚀 Centrado Absoluto e Inversión de Ejes en la Sección Hero

Para la sección de bienvenida principal, se modificó el comportamiento por defecto de Flexbox invirtiendo la dirección del flujo de los elementos (título `<h1>`, párrafo y botón CTA), obligándolos a ordenarse como una torre vertical perfectamente centrada:

```css
#hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
}

```

* **`flex-direction: column;`** 🧱 Invierte por completo la dirección de los ejes de Flexbox. El **Eje Principal** ahora corre de arriba hacia abajo (vertical), y el **Eje Secundario** corre de izquierda a derecha (horizontal).
* **`align-items: center;`** ↔️ Al estar invertidos los ejes, esta propiedad ahora controla la alineación sobre el nuevo eje secundario horizontal, arrastrando al título y al párrafo exactamente al centro de la pantalla.

---

#### 6. 🎯 Control de Herencia Individual mediante `align-self`

Debido a que las reglas generales de tu CSS forzaban a todos los elementos `<button>` a alinearse al inicio del contenedor (`align-self: flex-start;`), el botón interno del Hero ignoraba el centrado del padre. Se solucionó sobreescribiendo de manera específica su comportamiento:

```css
#hero button {
    align-self: center;
}

```

* **`align-self: center;`** 🎯 Le da la orden explícita a un elemento hijo flexible de romper la regla de alineación que tiene por defecto o la heredada de su padre, posicionándose de manera autónoma en el centro del eje secundario.

---

#### 7. 🗄️ Trazabilidad de Cambios y Resguardo en GitHub

Para cerrar el ciclo de la sesión práctica y asegurar que el código local de casa quede disponible para el entorno del laburo, se ejecutó la secuencia obligatoria de comandos en la consola:

```bash
# Modificaciones detectadas en styles.css e index.html
git add .

# Empaquetado definitivo con prefijo de buenas prácticas
git commit -m "feat: implementar layout con flexbox en navbar, beneficios y sección hero"

# Sincronización final enviando el historial a internet
git push origin main

```

