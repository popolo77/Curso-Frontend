¡De una, Mariano! Acá tenés la **Clase 5** completa, detallada al máximo nivel técnico y estructurada en un solo bloque de código Markdown para que la copies y la pegues directamente en tu archivo `clases/clase-05-grid.md`.

Este apunte incluye toda la teoría de maquetación bidimensional, la combinación con Flexbox y el flujo de Git profesional con el **Issue #1** que planificamos:

```markdown
# 🧱 Clase 5: CSS Grid, Grillas Bidimensionales y Combinación de Layouts

## 🎯 Objetivos de la clase
* Comprender la diferencia entre el diseño unidimensional (Flexbox) y el diseño bidimensional (CSS Grid).
* Dominar la activación de un contenedor Grid (`Grid Container`) y la declaración de columnas elásticas utilizando la unidad de fracción (`fr`).
* Implementar una estructura semántica en HTML para la sección de funcionalidades de *Uber Tracker*.
* Combinar CSS Grid (para la estructura externa) y Flexbox (para la alineación interna de las tarjetas).
* Consolidar el flujo de trabajo profesional de Git mediante la creación de un Issue, el trabajo en una rama aislada y la preparación para el Pull Request (PR).

---

## 1. 🎫 Flujo de Trabajo Profesional y Aislamiento de Rama

Para cumplir con las pautas de evaluación de la UTN y simular un entorno de desarrollo profesional, la maquetación de esta funcionalidad se inició documentando el requerimiento en GitHub:

1. **Creación del Issue #1:** Se registró en la pestaña de GitHub el requerimiento técnico: `feat: maquetar sección de funcionalidades complejas con CSS Grid`.
2. **Creación de la Rama Protegida:** Desde la terminal local de Visual Studio Code, se descargaron los cambios remotos y se creó una rama de trabajo dedicada para evitar alterar directamente la rama estable `main`:

```bash
# Sincronizar el estado de la computadora con la nube por seguridad
git checkout main
git pull origin main

# Crear y mudarse a la rama específica del Issue #1
git checkout -b feat/issue-1-css-grid

```

---

## 2. 🗺️ El Concepto Bidimensional de CSS Grid

A diferencia de Flexbox, que acomoda los elementos en una sola dimensión (filas **o** columnas), **CSS Grid** opera de forma **bidimensional**. Esto significa que nos permite controlar las filas y las columnas en forma de grilla al mismo tiempo, siendo la herramienta ideal para layouts complejos, tableros y galerías.

Al declarar la propiedad `display: grid;` sobre una caja contenedora, el navegador activa el contexto de maquetación de rejilla, transformando a los hijos directos en **Grid Items**.

---

## 3. 📊 Definición de Columnas Elásticas y la Unidad Fracción (`fr`)

Para evitar anclar el diseño a píxeles fijos que rompan la experiencia responsiva, se utiliza la unidad **`fr` (Fractional Unit)**. Esta unidad representa una fracción flexible del espacio libre disponible dentro del contenedor Grid.

* `grid-template-columns: 1fr 1fr;` ➡️ Divide el contenedor en 2 columnas de idéntico tamaño que se expanden y contraen proporcionalmente al tamaño de la pantalla.
* `grid-template-columns: 2fr 1fr;` ➡️ Genera 2 columnas donde la primera ocupará el doble de espacio que la segunda.

---

## 4. 🧱 Estructuración Semántica en HTML5

Para alojar las características de la plataforma de *Uber Tracker*, se maquetó un nuevo bloque estructural dentro de la etiqueta `<main>` en el archivo `index.html`, justo antes de la sección de `#contacto`:

```html
<section id="funcionalidades">
    <h2>Funcionalidades Clave</h2>
    <div class="grid-contenedor">
        <div class="tarjeta-grid">
            <span class="icono">⚙️</span>
            <h3>Soporte 24/7</h3>
            <p>Atención prioritaria ante incidentes en viaje para que nunca dejes de facturar.</p>
        </div>
        <div class="tarjeta-grid">
            <span class="icono">⚡</span>
            <h3>Alertas de Tarifa</h3>
            <p>Notificaciones en tiempo real cuando se activen multiplicadores dinámicos en tu zona.</p>
        </div>
        <div class="tarjeta-grid">
            <span class="icono">🚗</span>
            <h3>Calculadora de Desgaste</h3>
            <p>Resta de forma automática la depreciación del vehículo y el service oficial.</p>
        </div>
        <div class="tarjeta-grid">
            <span class="icono">📈</span>
            <h3>Historial de Viajes</h3>
            <p>Gráficos detallados de tus horas de conducción más rentables de la semana.</p>
        </div>
    </div>
</section>

```

---

## 5. 🎨 Estilización de la Grilla y Control de Espaciados

Para evitar la superposición o amontonamiento de los elementos, se aplicaron reglas de Grid en el archivo `styles.css` preservando la herencia de los estilos globales:

```css
.grid-contenedor {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}

```

### 🧠 Conceptos Técnicos Consolidados de la Grilla:

* **`display: grid;`** 🧱 Activa el motor de renderizado bidimensional.
* **`grid-template-columns: 1fr 1fr;`** 📊 Define una estructura fija de dos columnas elásticas. El navegador calcula automáticamente que el excedente de tarjetas (las tarjetas 3 y 4) debe saltar a una nueva fila sin necesidad de crear contenedores extra.
* **`gap: 20px;`** 📐 Introduce un espacio físico uniforme de 20 píxeles tanto horizontalmente (entre columnas) como verticalmente (entre filas), eliminando el uso de márgenes complejos.

---

## 6. 🤝 Combinación Estratégica: Grid (Layout) + Flexbox (Componente)

Una de las mejores prácticas de la industria es combinar ambas tecnologías: utilizar **CSS Grid** para la estructura general de la página o la sección, y **Flexbox** para centrar y ordenar el contenido interno de cada tarjeta individual.

```css
.tarjeta-grid {
    background-color: var(--color-tarjeta);
    padding: 25px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
    
    /* Activación de Flexbox para el contenido de la tarjeta */
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.tarjeta-grid .icono {
    font-size: 2rem;
}

.tarjeta-grid h3 {
    margin: 0;
    color: var(--color-principal);
}

.tarjeta-grid p {
    margin: 0;
    font-size: 0.95rem;
    color: var(--color-texto);
}

```

### 🧠 Conceptos Técnicos Consolidados de la Combinación:

* **Flexbox en la tarjeta:** Al declarar `display: flex;` y `flex-direction: column;` en cada `.tarjeta-grid`, controlamos que el emoji, el título `<h3>` y el párrafo `<p>` se alineen verticalmente como una pila limpia y respondan de forma consistente al `gap: 10px;` interno.

---

## 7. 🗄️ Trazabilidad de Cambios y Resguardo de la Rama

Una vez verificado que el diseño se renderiza perfectamente en el navegador en dos columnas simétricas con tarjetas blancas estilizadas, se ejecuta el resguardo en la rama dedicada para el posterior Pull Request:

