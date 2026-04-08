```markdown
# Infografía Interactiva — Top 5 Pensamiento Crítico

Infografía educativa de tipo "lista interactiva" construida exclusivamente con **HTML semántico y CSS puro (Vanilla CSS)**, sin JavaScript ni frameworks. Presenta los 5 hallazgos clave del paper sobre la escala CTAS de pensamiento crítico en estudiantes universitarios italianos.

---

## 📁 Estructura del proyecto

```
infografia-pensamiento-critico/
│
└── index.html          ← Archivo único (HTML + CSS embebido)
```

No requiere dependencias externas, procesos de compilación ni servidores especiales. Se abre directamente en cualquier navegador moderno.

---

## 🏗️ Arquitectura del HTML

El documento sigue una estructura semántica minimalista:

```html
<body>
  <main class="infographic">
    <header>          ← Título, etiqueta y subtítulo
    <ol>              ← Lista ordenada (5 ítems)
      <li>            ← Cada ítem contiene:
        <div>         ←   .icon-container (efecto semicírculos)
          <span>      ←     .icon-emoji (emoji visible)
        <div>         ←   .text-container
          <span>      ←     .step-number (numeración)
          <h3>        ←     .item-title (título con línea ondulada)
          <p>         ←     .item-desc (descripción)
    <footer>          ← Fuente científica y crédito de diseño
```

### Decisiones de estructura

| Decisión | Razón |
|---|---|
| `<ol>` en lugar de `<ul>` | La lista tiene un orden secuencial intencional (del 1 al 5) |
| `<h3>` para los títulos | Jerarquía correcta: `<h1>` en el header → `<h3>` dentro de la lista |
| `aria-hidden="true"` en iconos | Los emojis son decorativos; no aportan información adicional al lector de pantalla |
| Sin `<div>` envolventes extra | Cada `<li>` actúa como tarjeta directa; no hay wrappers innecesarios |

---

## 🎨 Efectos CSS implementados

### Efecto #18 — Desplazamiento del icono (semicírculos)

Transforma un marcador de lista estático en un elemento circular animado con dos mitades de color diferente.

**Mecanismo técnico:**

```
┌─ .icon-container ──────────────────┐
│  overflow: hidden                   │
│  border-radius: 50%  (clip circular)│
│                                     │
│  ┌─ ::before ─────────────┐        │
│  │  Círculo completo      │        │
│  │  top: -50%             │        │
│  │  → Solo mitad inferior │        │
│  │  → SEMICÍRCULO SUPERIOR│        │
│  │  Color: #2D6A9F        │        │
│  └────────────────────────┘        │
│                                     │
│  ┌─ ::after ──────────────┐        │
│  │  Círculo completo      │        │
│  │  bottom: -50%          │        │
│  │  transform: rotateX(-90°)      │
│  │  → Invisible inicialmente│     │
│  │  → SEMICÍRCULO INFERIOR │      │
│  │  Color: #48C9B0         │      │
│  └─────────────────────────┘      │
│                                     │
│       [ 🧠 ]  ← .icon-emoji       │
│       z-index: 2 (encima de todo)  │
└─────────────────────────────────────┘
```

**Al hacer hover (`li:hover`):**
```css
.icon-container::after {
    transform: rotateX(0deg);  /* De -90° a 0° → se revela */
}
```

La propiedad `perspective: 300px` en el contenedor padre da profundidad a la rotación, creando un efecto de "puerta que se abre" en lugar de un giro plano.

---

### Efecto #24 — Línea ondulada animada

Revela una onda sinusoidal en movimiento debajo del título al pasar el cursor.

**Mecanismo técnico:**

1. **SVG base64**: Una onda sinusoidal dibujada como `<path>` con `stroke="#48C9B0"`, codificada en base64 y asignada como `background-image`.

2. **Repetición horizontal**: `background-repeat: repeat-x` con `background-size: 120px 8px` (coincide con el `viewBox` del SVG).

3. **Revelado progresivo**: El pseudoelemento parte con `opacity: 0` y `scaleX(0)`, y al hover transiciona a `opacity: 1` y `scaleX(1)` con `transform-origin: left center` (la onda se "dibuja" de izquierda a derecha).

4. **Animación continua**: Una vez revelada, `@keyframes wave-slide` desplaza `background-position` de `0` a `120px` en loop infinito, creando el efecto de movimiento horizontal.

```css
@keyframes wave-slide {
    0%   { background-position: 0 0; }
    100% { background-position: 120px 0; }
}
```

> **Nota importante**: El valor `120px` en el keyframe DEBE coincidir con el ancho del SVG. Si reemplazas el SVG, ajusta ambos valores.

---

## 🔧 Guía de personalización

### Cambiar el color del semicírculo superior
```css
.icon-container::before {
    background: #TU_COLOR;   /* Línea 1 */
}
```

### Cambiar el color del semicírculo inferior
```css
.icon-container::after {
    background: #TU_COLOR;   /* Línea 1 */
}
```

### Ajustar la velocidad de rotación del semicírculo
```css
.icon-container::after {
    transition: transform 0.4s ease-in-out;
    /*                     ^^^
         0.2s = rápido
         0.4s = por defecto
         0.8s = lento elegante
         1.2s = reveal cinematográfico
    */
}
```

### Reemplazar el SVG de la línea ondulada

1. Diseña tu SVG (recomendado: viewBox="0 0 [ancho] [alto]")
2. Codifícalo en base64 desde [base64encode.org](https://www.base64encode.org/)
3. Reemplaza la cadena en esta línea:
```css
.item-title::after {
    background-image: url("data:image/svg+xml;base64,TU_CADENA_AQUI");
    background-size: [ancho]px [alto]px;  /* Ajustar al nuevo SVG */
}
```
4. Actualiza el keyframe para que coincida con el ancho:
```css
@keyframes wave-slide {
    100% { background-position: [ancho]px 0; }
}
```

### Ajustar la velocidad de la onda
```css
.item-list li:hover .item-title::after {
    animation: wave-slide 1.5s linear infinite;
    /*                  ^^^^
        0.8s = onda rápida
        1.5s = por defecto
        3.0s = onda lenta y relajada
    */
}
```

### Cambiar colores generales

| Variable | Selector | Propiedad |
|---|---|---|
| Color primario | `.icon-container::before` | `background` |
| Color secundario | `.icon-container::after`, SVG base64 | `background` / `stroke` |
| Fondo de tarjetas | `.item-list li` | `background` |
| Color de fondo general | `body` | `background` |

---

## 📱 Estrategia responsiva (Mobile First)

El CSS define estilos base para dispositivos móviles y escala progresivamente:

| Breakpoint | Dispositivo objetivo | Cambios principales |
|---|---|---|
| Base (< 640px) | Móvil | Tamaño compacto, padding reducido, iconos 54px |
| `≥ 640px` | Tablet | Títulos más grandes, iconos 62px, más separación |
| `≥ 1024px` | Desktop | Iconos 68px, tipografía ampliada, padding generoso |
| `≥ 1280px` | Pantalla grande | Máximo espaciado, títulos 2.6rem |

No se usa `display: grid` ni cambios de columna para mantener la simplicidad de la lista vertical en todos los tamaños. El diseño de dos columnas interna (icono + texto) se logra con `flexbox` en cada `<li>`.

---

## 🚀 Uso

1. Descargar o copiar `index.html`
2. Abrir en cualquier navegador moderno (Chrome, Firefox, Safari, Edge)
3. Pasar el cursor sobre cada ítem para ver los efectos

No requiere:
- ❌ Servidor web
- ❌ Node.js o npm
- ❌ Compiladores (Sass, PostCSS)
- ❌ JavaScript
- ❌ Conexión a internet (los fuentes se cargan vía CDN pero degradan gracefully)

---

## 🌐 Compatibilidad con navegadores

| Navegador | Soporte |
|---|---|
| Chrome 88+ | ✅ Completo |
| Firefox 85+ | ✅ Completo |
| Safari 14+ | ✅ Completo |
| Edge 88+ | ✅ Completo |
| Internet Explorer 11 | ❌ No compatible (`perspective`, `background-image` base64 en pseudoelementos) |

---

## 📄 Licencia del contenido

El contenido textual de la infografía corresponde al artículo científico:

> *Development and psychometric properties of the critical thinking attitude scale in Italian college students*
> DOI: [10.3389/fpsyg.2025.1599920](https://doi.org/10.3389/fpsyg.2025.1599920)

Diseño: **Ana Cuadros**

---

## 📋 Checklist de implementación

- [x] HTML semántico (`<main>`, `<header>`, `<ol>`, `<li>`, `<footer>`)
- [x] CSS puro sin JavaScript
- [x] Efecto #18 — Semicírculos con `rotateX` y `perspective`
- [x] Efecto #24 — Línea ondulada con SVG base64 + `@keyframes`
- [x] `transition: all 0.4s ease-in-out` en todos los elementos interactivos
- [x] Mobile First con 4 breakpoints
- [x] Footer con fuente y crédito exactos
- [x] Comentarios didácticos en el CSS
- [x] Cero dependencias de build
- [x] Accesibilidad básica (`aria-hidden`, jerarquía de encabezados)
```
