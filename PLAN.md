# Plan del proyecto: La lógica del antagonismo

## Objetivo

Un cuadro interactivo en HTML que resuma, de forma didáctica y visual, cómo la tradición marxista y posmarxista ha usado la contraposición de dos frentes para construir identidad política y movilizar. Recorre su evolución desde la lucha de clases hasta la interseccionalidad y explica la motivación estructural del patrón.

**Público:** lector curioso sin formación especializada.
**Tono:** divulgativo y equilibrado. Explica el mecanismo, señala que no es exclusivo de la izquierda e incluye críticas y defensas.

## Estructura de contenidos (secciones de `index.html`)

| # | Sección | Qué enseña | Interacción |
|---|---------|------------|-------------|
| – | **Portada** | La pregunta central y la tesis en una frase | Ninguna |
| 1 | **Evolución** | Seis etapas: Marx, crisis de 1914-1923, Gramsci, Escuela de Frankfurt, Laclau y Mouffe, interseccionalidad | Clic en cada etapa: binomio, eje, tesis, ejemplo y qué provocó el siguiente salto |
| 2 | **El giro clave** | De "la economía produce conciencia" a "el discurso construye identidad" | Conmutador Marx / Gramsci / Laclau sobre un mismo diagrama |
| 3 | **Laboratorio** | La cadena de equivalencias: demandas heterogéneas contra un enemigo común, que se vuelve más abstracto al añadir grupos | Activar grupos y ver cambiar el nombre común, el enemigo, los medidores y las tensiones |
| 4 | **El espejo** | El mismo esquema en otros movimientos y el concepto de significante vacío | Pestañas comparativas y selector de significantes |
| 5 | **¿Por qué siempre un contrario?** | La identidad negativa como motivación estructural, con críticas y defensas (agonismo de Mouffe) | Tarjetas desplegables |
| 6 | **Los incentivos** | Por qué gana el antagonismo: elección pública, ignorancia e irracionalidad racional, beneficios concentrados y costes dispersos | Selector de actores |
| 7 | **Consecuencias de segundo y tercer orden** | Bastiat, Hazlitt y Sowell; por qué el discurso simplista las ignora; el círculo vicioso; el matiz de Hirschman | Ventana rota, ejercicio "¿y después qué?" con cinco casos |
| 8 | **Cómo protegerte** | Pensamiento crítico (evidencia y matices), nueve hábitos de defensa y un cierre sobre el camino hacia la verdad | Analizador de mensajes y clasificador de frases (hecho, causa o valor) |
| 9 | **Ponte a prueba** | Repaso final de todo el recorrido | Cuestionario con corrección y explicación |

**Lógica del orden:** primero el mecanismo (1-4), después por qué se necesita un enemigo (5), por qué ese esquema se impone (6) y qué provoca (7). Al final, cómo defenderse (8) y el repaso (9).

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
