# Plan del proyecto: La lógica del antagonismo

## Objetivo

Un cuadro interactivo en HTML que resuma, de forma didáctica y visual, cómo la tradición marxista y posmarxista ha usado la contraposición de dos frentes para construir identidad política y movilizar. Recorre su evolución desde la lucha de clases hasta la interseccionalidad y explica la motivación estructural del patrón.

**Público:** lector curioso sin formación especializada.
**Tono:** divulgativo y equilibrado. Explica el mecanismo, señala que no es exclusivo de la izquierda e incluye críticas y defensas.

## Estructura de contenidos (secciones de `index.html`)

| # | Sección | Qué enseña | Interacción |
|---|---------|------------|-------------|
| 1 | **Portada** | La pregunta central y la tesis en una frase | Ninguna |
| 2 | **Línea del tiempo** | Seis etapas: Marx, crisis de 1914-1923, Gramsci, Escuela de Frankfurt, Laclau y Mouffe, interseccionalidad | Clic en cada etapa: binomio, eje, tesis, ejemplo y qué provocó el siguiente salto |
| 3 | **El giro clave** | De "la economía produce conciencia" a "la cultura construye identidad" | Conmutador Marx ⇄ Gramsci sobre un mismo diagrama |
| 4 | **Laboratorio de la cadena de equivalencias** | Cómo demandas heterogéneas se unen contra un enemigo común, por qué el enemigo se vuelve más abstracto al añadir grupos y dónde aparecen las tensiones | El usuario activa grupos y ve cambiar en tiempo real el nombre común, el enemigo, la amplitud, la coherencia y los conflictos internos |
| 5 | **El espejo** | El mismo esquema en otros movimientos (populismo de derechas, nacionalismo) | Pestañas comparativas |
| 6 | **¿Por qué siempre un contrario?** | La identidad negativa como motivación estructural, con críticas y defensas (agonismo de Mouffe) | Tarjetas desplegables |
| 7 | **Ponte a prueba** | Repaso con preguntas de recuerdo activo | Cuestionario con corrección y explicación |
| 8 | **Cómo protegerte** | La reflexión "¿basta con pensar de forma crítica?" (dato de Kahan, evidencia y tres matices), la teoría de incentivos por actor, ocho hábitos de defensa y un cierre sobre el camino hacia la verdad (cinco pasos) con dos preguntas finales | Selector de actores (incentivos), analizador de mensajes y clasificador de frases (hecho, causa o valor) |

## Decisiones técnicas

- **Un solo archivo `index.html`** con CSS y JS integrados y sin dependencias ni compilación. Se abre con doble clic y se publica tal cual en GitHub Pages.
- **Los datos están separados de la vista:** las etapas, demandas, tensiones y preguntas viven en objetos JS al principio del script, así que ampliar contenido no exige tocar la lógica.
- **Tema claro/oscuro** según la preferencia del sistema, con tokens CSS.
- **Diseño adaptable** a móvil (mínimo 360 px de ancho).
- **Accesibilidad:** botones reales, `aria-pressed` y `aria-expanded`, contraste AA y navegación por teclado.

## Estructura del repositorio

```
logica-del-antagonismo/
├── index.html     # el cuadro interactivo
├── PLAN.md        # este documento
├── README.md      # descripción y cómo abrirlo
└── LICENSE        # MIT (código) / CC BY 4.0 (textos)
```

## Hoja de ruta

1. **v1.0:** las ocho secciones anteriores.
2. **v1.1:** publicar en GitHub Pages.
3. **v1.2 (opcional):**
   - Citas textuales con referencia de página.
   - Modo "presentación" a pantalla completa.
   - Una sección sobre el antagonismo en la derecha, desarrollada con la misma profundidad.
4. **v1.3 (opcional):** exportar a PDF o fichas de repaso imprimibles.

## Criterios de calidad

- Cada afirmación histórica es verificable (fechas, obras, autores).
- Cada etapa tiene al menos un ejemplo concreto.
- No se presenta el patrón como exclusivo de una ideología, y las críticas conviven con las defensas.
