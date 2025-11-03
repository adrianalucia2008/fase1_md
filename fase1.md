
## 🪴 Introducción
**Eco Huertas** es un proyecto web orientado a la promoción de huertos ecológicos y sostenibles.  
El objetivo de este análisis es comprender cómo **TailwindCSS** potencia el desarrollo visual, cómo se gestionan los **tokens de diseño**, el uso del **modo oscuro** y las **buenas prácticas de accesibilidad** en un entorno real.

---

## 🌿 1. Mapa de Secciones del Proyecto

| Sección | Descripción | Elementos principales |
|----------|--------------|-----------------------|
| **Header** | Barra superior con logotipo, navegación y cambio de modo oscuro. | Logo, menú, switch dark/light. |
| **Hero** | Presentación visual del proyecto con llamada a la acción. | Imagen de fondo, título, botón principal. |
| **Grid de Cultivos** | Muestra los tipos de cultivos disponibles. | Tarjetas con fotos y descripciones. |
| **Seasons (Temporadas)** | Expone los cultivos por estaciones del año. | Filtros, íconos, grillas dinámicas. |
| **Testimonials** | Opiniones de usuarios y agricultores. | Cards con fotos, nombres y citas. |
| **CTA (Call to Action)** | Sección motivadora para unirse a Eco Huertas. | Texto persuasivo, botón de registro. |
| **Contacto** | Formulario para comunicación directa. | Inputs, botones, validaciones. |
| **Suscripción** | Invitación a recibir boletines ecológicos. | Email input + botón enviar. |
| **Footer** | Cierre del sitio con enlaces y redes. | Navegación secundaria, créditos. |

---

## 🎨 2. Inventario de Tokens

Los **tokens de diseño** son variables reutilizables que mantienen coherencia visual en el proyecto.  
Estos definen los colores, tipografías, espaciados, sombras y radios que conforman la identidad visual de **Eco Huertas**.

### Paleta de Colores
```js
--color-primary: #4CAF50;   /* Verde natural */
--color-secondary: #A3D9A5; /* Verde claro */
--color-accent: #FFC107;    /* Amarillo cálido */
--color-bg: #FFFFFF;        /* Fondo claro */
--color-bg-dark: #1A1A1A;   /* Fondo oscuro */
--color-text: #333333;
```

### Tipografía
```js
--font-primary: 'Inter', sans-serif;
--font-secondary: 'Roboto Slab', serif;
```

### Espaciado y Tamaños
```js
--spacing-xs: 0.5rem;
--spacing-sm: 1rem;
--spacing-md: 1.5rem;
--spacing-lg: 2rem;
--radius-card: 1rem;
--shadow-base: 0 2px 8px rgba(0, 0, 0, 0.1);
```

Estos tokens fueron integrados en `tailwind.config.js` mediante `theme.extend` para permitir una personalización coherente y modular.

---

## ⚙️ 3. Utilidades de TailwindCSS por Sección

TailwindCSS permite construir interfaces mediante clases utilitarias, favoreciendo la rapidez, consistencia y mantenibilidad.  
A continuación, se detallan las principales utilidades aplicadas a cada sección.

### Header
- **Clases:** `flex`, `justify-between`, `items-center`, `bg-primary/80`, `backdrop-blur`.
- **Modo oscuro:** `dark:bg-gray-900`.
- **Reutilización:** Navbar como componente con `@apply flex items-center gap-4`.

### Hero
- **Clases:** `grid place-items-center h-screen bg-cover bg-center`.
- **Texto adaptativo:** `text-4xl md:text-6xl font-bold`.
- **Interacción:** `transition hover:scale-105` para CTA.

### Grid de Cultivos
- **Diseño adaptable:** `grid grid-cols-1 md:grid-cols-3 gap-6`.
- **Cards:** `shadow-lg rounded-2xl p-4 hover:shadow-xl transition`.
- **Imágenes:** `object-cover rounded-xl`.

### Seasons
- **Filtros:** `flex gap-2 border-b`.
- **Estado activo:** `border-b-2 border-primary font-semibold`.
- **Layout:** `grid grid-cols-2 md:grid-cols-4 gap-4`.

### Testimonials
- **Diseño:** `grid md:grid-cols-2 gap-4 p-6 rounded-xl bg-secondary/20 dark:bg-gray-800`.
- **Animación:** `duration-300 hover:scale-105`.

### CTA
- **Estilo:** `text-center py-12 bg-accent text-white rounded-2xl shadow-md`.
- **Efecto hover:** `hover:bg-accent/90 transition`.

### Contacto y Suscripción
- **Campos accesibles:** `focus:ring focus:ring-primary/50 focus:outline-none`.
- **Diseño:** `flex flex-col gap-4 max-w-md mx-auto`.
- **Accesibilidad:** uso de `aria-label` y `placeholder:text-gray-500`.

### Footer
- **Estructura:** `flex flex-col md:flex-row justify-between items-center py-6 border-t`.
- **Modo oscuro:** `dark:text-gray-300`.
- **Distribución:** `space-y-2 md:space-y-0`.

---

## 🌗 4. Modo Oscuro (Dark Mode)

TailwindCSS permite manejar fácilmente el modo oscuro con la propiedad `darkMode` en su configuración.  
En **Eco Huertas**, se implementa con el modo `"class"`:

```js
// tailwind.config.js
module.exports = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        primary: '#4CAF50',
        accent: '#FFC107',
      },
    },
  },
};
```

El modo oscuro se controla mediante un **switch** en el header:

```js
// toggleDarkMode.js
const toggle = document.getElementById('darkModeToggle');
toggle.addEventListener('click', () => {
  document.documentElement.classList.toggle('dark');
});
```

Ejemplo de aplicación:
```html
<div class="bg-white dark:bg-gray-900 text-gray-800 dark:text-gray-100 transition-colors">
  Contenido accesible en ambos modos.
</div>
```

**Ventajas:**
- Reduce la fatiga visual.
- Mejora la experiencia del usuario.
- Permite coherencia visual con mínima configuración adicional.

---

## ♻️ 5. Componentes Reutilizables

El uso de componentes con `@apply` en Tailwind simplifica la estructura del proyecto y promueve la coherencia.

### Ejemplos

**Button**
```css
.btn {
  @apply px-4 py-2 rounded-xl font-semibold bg-primary text-white hover:bg-green-600 transition;
}
```

**CardCultivo**
```css
.card-cultivo {
  @apply bg-white dark:bg-gray-800 shadow-md rounded-2xl p-4;
}
```

**InputForm**
```css
.input-form {
  @apply w-full border rounded-lg p-2 focus:border-primary focus:ring-2 focus:ring-primary/30;
}
```

**Beneficios:**
- Reducción de código repetitivo.
- Facilidad de mantenimiento.
- Mayor consistencia en todo el diseño.

---

## 👁️ 6. Accesibilidad Visual

La accesibilidad es un pilar del diseño de **Eco Huertas**, buscando inclusión y buena experiencia para todos los usuarios.

### Prácticas Implementadas
- **Contraste adecuado** entre texto y fondo (`text-gray-900` sobre `bg-white`).
- **Fuentes escalables** con unidades relativas (`rem`).
- **Roles ARIA** en elementos interactivos.
- **Indicadores de foco visibles:**  
  `focus:outline-none focus:ring-2 focus:ring-accent`.
- **Animaciones suaves** y no intrusivas (`transition-all ease-in-out`).
- **Compatibilidad con lectores de pantalla** mediante etiquetas `aria-label` y `alt`.

---

## 💡 7. Propuesta de Mejora Conceptual

1. **Centralizar tokens** de color, tipografía y espaciado en un archivo independiente para mantener escalabilidad.  
2. Implementar un **modo alto contraste** adicional para usuarios con visión reducida.  
3. Integrar librerías como **Headless UI** o **Radix** para componentes accesibles y dinámicos.  
4. Usar herramientas como **Lighthouse** o **axe-core** para medir la accesibilidad.  
5. Extender los componentes reutilizables hacia una **librería interna de UI** (por ejemplo, `@eco/components`).

---

## ✅ Conclusión

TailwindCSS ofrece un flujo de trabajo moderno y eficiente, ideal para proyectos reales como **Eco Huertas**.  
Su enfoque basado en utilidades permite mantener coherencia visual, optimizar la estructura del código y garantizar una experiencia accesible.  

Gracias al uso de **tokens de diseño**, **modo oscuro** y **buenas prácticas de accesibilidad**, el proyecto logra un equilibrio entre estética, funcionalidad y sostenibilidad digital.
"""

path = Path("/mnt/data/analisis-eco-huertas-completo.md")
path.write_text(md_content, encoding="utf-8")
path