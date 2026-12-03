# Guía de estilos – Nuevo Horizonte

**Proyecto:** Página web de un partido político ficticio  
**Versión:** 1.0  
**Tecnologías:** HTML5 y CSS3  
**Enfoque de diseño:** Mobile First

---

## 1. Identidad visual

Nuevo Horizonte utiliza una identidad visual moderna, sencilla y cercana. El diseño pretende transmitir:

- Participación ciudadana.
- Unión y compromiso.
- Igualdad de oportunidades.
- Sostenibilidad.
- Transparencia y confianza.

La imagen gráfica combina tonos verdes, asociados a la naturaleza y la confianza, con detalles naranjas que aportan energía y dinamismo.

## 2. Paleta de colores

| Variables                | Color                    | Código hexadecimal           | Aplicación                                                                        |
| ------------------------ | ------------------------ | ---------------------------- | --------------------------------------------------------------------------------- |
| --color-principal        | Verde principal          | `#254C3B`                    | Títulos del main                                                                  |
| --color-oscuro           | Verde oscuro             | `#203B30`                    | Pie de página                                                                     |
| --color-secundario       | Naranja                  | `#D39B43`                    | Botones y elementos destacados                                                    |
| --color-secundario-hover | Naranja oscuro           | `#B77C28`                    | Estado hover icono de las card                                                    |
| --color-destacado        | Amarillo claro           | `#F0C477`                    | Etiquetas. Estado hover enlaces del pie y icono del pie                           |
| --color-texto            | Gris oscuro              | `#263238`                    | Texto general                                                                     |
| --color-fondo            | Gris claro               | `#F1F4F1`                    | Fondos de secciones impares del main                                              |
| --color-contraste        | Blanco                   | `#FFFFFF`                    | Fondos y textos sobre oscuro. fondo cards, texto pie, texto portada. Fondo página |
| -                        | Blanco con transparencia | `rgba(255, 255, 255, 0.644)` | Fondo de la cabecera                                                              |

## 3. Tipografía

Se utiliza Arial como tipografía principal por su buena legibilidad y disponibilidad en diferentes sistemas operativos.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

### Jerarquía tipográfica

| Elemento                   |   Móvil | Escritorio |
| -------------------------- | ------: | ---------: |
| Título principal (h1)      | 2.5 rem |  3–4.5 rem |
| Títulos de sección (h2)    | 1.7 rem |      2 rem |
| Títulos de propuestas (h3) | 1.3 rem |    1.3 rem |
| Texto general              |   1 rem |    1.1 rem |
| Texto de portada           |   1 rem |    1.2 rem |
| Navegación                 | 0.9 rem |      1 rem |

Los títulos principales utilizan un grosor destacado y un interlineado reducido para mejorar su impacto visual.

## 4. Distribución y dimensiones

La página utiliza un contenedor común para mantener alineados los contenidos.

### Dimensiones principales

| Elemento                               | Dimensión              |
| -------------------------------------- | ---------------------- |
| Ancho del contenedor                   | 90%                    |
| Ancho máximo del contenedor            | 1200 px                |
| Ancho del logotipo                     | 190 px aproximadamente |
| Ancho máximo del contenido de portada  | 700 px                 |
| Ancho máximo de portada_texto          | 600px                  |
| Altura mínima de portada en móvil      | 500 px                 |
| Altura mínima de portada en escritorio | 650 px                 |

La imagen del logotipo debe conservar sus proporciones originales.

La fotografía de portada debe ocupar toda la superficie de la sección, manteniendo su proporción y adaptándose al espacio disponible.

### 5.4. Sección de propuestas

Las propuestas se presentan en tarjetas blancas sobre un fondo verde muy claro.

- Tres tarjetas en escritorio.
- Una tarjeta por fila en móviles.
- Bordes redondeados.
- Títulos en verde principal.
- Separación entre tarjetas mediante Grid.
- Iconos de Font Awesome relacionados con cada propuesta.

Las tarjetas utilizan la clase .cards\_\_card y se agrupan dentro de una lista con la clase .cards.

### 5.5. Pie de página

El pie utiliza verde oscuro como fondo y texto blanco.

Se organiza en tres zonas:

- Zona izquierda: nombre del partido y eslogan.
- Zona central: enlaces de navegación.
- Zona derecha: iconos de redes sociales e información de derechos de autor.

Incluye los enlaces a Facebook, Instagram, X, YouTube, Telegram y WhatsApp, representados mediante iconos de Font Awesome.

Efectos hover:

- Los enlaces de navegación cambian su color a amarillo claro.
- Los iconos de las redes sociales deben presentar un cambio visual al pasar el ratón por encima, manteniendo la coherencia con los colores corporativos.

## 6. Diseño adaptable: Mobile First

El desarrollo comienza con los estilos para móviles y posteriormente se adapta a pantallas mayores.

### Puntos de ruptura

| Dispositivo       | Ancho         |
| ----------------- | ------------- |
| Móviles           | Hasta 767 px  |
| Escritorio grande | Desde 1200 px |

## 7. Accesibilidad

El diseño debe respetar los principios básicos de accesibilidad:

- Utilizar HTML5 semántico.
- Mantener una jerarquía correcta de encabezados.
- Incluir etiquetas descriptivas en los enlaces.
- Utilizar textos con contraste suficiente respecto al fondo.
- Permitir la navegación mediante teclado.
- Mantener indicadores visibles de foco.
- No utilizar únicamente el color para transmitir información.
- Utilizar imágenes de fondo solamente cuando tengan una finalidad decorativa.

Ejemplo de indicador de foco:

```css
a:focus-visible {
  outline: 3px solid var(--color-secundario);
  outline-offset: 4px;
}
```

## 8. Organización de archivos

```text
nuevo-horizonte/
│
├── index.html
│
├── css/
│   └── estilos.css
│
└── img/
    ├── logo.png
    └── portada.jpg
```

## 9. Criterios generales de diseño

Para mantener la coherencia visual de la página se deben respetar las siguientes reglas:

1. Utilizar siempre la paleta de colores definida.
2. Mantener Arial como tipografía principal.
3. Aplicar el diseño Mobile First.
4. Utilizar el verde para títulos y elementos institucionales.
5. Reservar el naranja para botones y elementos destacados.
6. Mantener una separación visual adecuada entre secciones.
7. Utilizar fotografías de buena calidad.
8. Mantener la coherencia entre cabecera, contenido y pie de página.

---

**Fin de la guía de estilos – Nuevo Horizonte**

_Documento de referencia para el desarrollo y mantenimiento del proyecto web._
