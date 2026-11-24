# Guía de Estilos: San Martiño e o Magosto (Vilanova de Arousa)

Esta guía documenta los fundamentos visuales, tipográficos, de diseño y componentes de interfaz utilizados en la web temática sobre la tradición gallega del Magosto en Vilanova de Arousa.

---

## 1. Paleta de Colores

La paleta cromática está inspirada en el otoño gallego, las castañas asadas, la madera y el calor del fuego, utilizando tonos tierra, cremas cálidos y acentos anaranjados.

### Colores Principales y de Marca

| Token / Variable CSS        | Muestra / Hex | Uso Principal                                                                            |
| :-------------------------- | :------------ | :--------------------------------------------------------------------------------------- |
| `--color-secundario`        | `#633b25`     | barra de navegación, botones y tarjeta de fecha.                                         |
| `--color-sobretitulos`      | `#b65b2c`     | estado _hover_ en datos destacados.                                                      |
| Línea inferior enlaces menu | `#ffd18a`     | Línea inferior que aparece al tener enlaces activos/hover del menú y del pie de página.  |

### Fondos y Superficies

### Textos y Bordes

| Token / Variable CSS             | Muestra / Hex | Uso Principal                                                       |
| :------------------------------- | :------------ | :------------------------------------------------------------------ |
| `--color-texto-cabecera`         | `#fff8ed`     | Texto claro sobre fondos oscuros (bloque de fecha).                 |

### Estados de Validación (Formularios)

## 2. Tipografía

El sistema tipográfico combina una fuente _serif_ robusta con remates cuadrados para los encabezados (evocando tradición y cartelería clásica) y una _sans-serif_ humanista para garantizar una lectura cómoda en textos largos.

### Familias Tipográficas

- **Títulos (`--fuente-titulos`):** `'Arvo', Verdana, Geneva, Tahoma, sans-serif`
  - Pesos disponibles: Regular (`400`), Italic (`400`), Bold (`700`), Bold Italic (`700`).
- **Cuerpo (`--fuente-cuerpo`):** `'Lato', Georgia, 'Times New Roman', serif`
  - Pesos disponibles: Regular (`400`), Italic (`400`), Bold (`700`), Bold Italic (`700`).

### Escala Tipográfica y Jerarquía

## 3. Estructura y Layout (Grid y Responsive)

La maquetación utiliza **CSS Grid** tanto para la estructura global como para la organización del contenido principal.

### Estructura Global (`body`)

- **Distribución:** 1 columna y 4 filas (`cabecera`, `menu`, `contenido`, `pie`).

### Puntos de Ruptura (_Breakpoints_)

1. **Móvil (`< 768px`):**
   - Todas las secciones apiladas en una única columna.
   - Cabecera centrada.
2. **Tableta (`≥ 768px`):**
   - La cuadrícula de tarjetas (`.cards`) pasa a ser multi-columna automática: `repeat(auto-fit, minmax(280px, auto))`.
3. **Escritorio (`≥ 1024px`):**
   - La cabecera distribuye el logotipo y el título en los extremos (`justify-content: space-between`).
   - La sección `.introduccion` divide el texto y el bloque de fecha en 2 columnas (`1fr auto`).
   - Las secciones `.lendas` y `.contacto` se posicionan lado a lado en dos columnas iguales.

---

## 4. Componentes de Interfaz

### Paneles Contenedores (`.panel`)

### Menú principal (`.menu`)

### Tarjetas de Tradiciones (`.card`)

### Cartel Ilustrativo (`.cartel`)

### Cards (.cards)

### Botones (`.btn`)

### Formularios (`.contacto`)