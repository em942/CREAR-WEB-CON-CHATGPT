# Sistema de estilos web Baética

Este directorio contiene una base reutilizable para futuros proyectos web.

## Archivo principal
`baetica-brand.css`

Incluye:
- paleta de color
- tipografía base
- espaciado
- contenedores
- header
- hero
- grids
- cards
- botones
- tablas
- pasos
- destacados
- tags
- checklists
- niveles de estado
- footer
- responsive

## Convención de clases
Todas las clases empiezan por `bae-` para evitar conflictos con estilos específicos de cada proyecto.

Ejemplos:
- `.bae-container`
- `.bae-h1`
- `.bae-card`
- `.bae-btn`
- `.bae-grid-3`
- `.bae-quote`

## Personalización por proyecto
En cada proyecto se recomienda crear un segundo archivo:

`project.css`

y redefinir solo las variables necesarias:

```css
:root{
  --bae-accent:#xxxxxx;
  --bae-max:1280px;
}
```

De esta forma se mantiene el sistema Baética y se adapta el proyecto sin tocar la base.

## Tipografía
La familia definida es Lato. Si se usa desde Google Fonts o desde un servidor propio, se debe cargar antes de `baetica-brand.css`.

## Estructura recomendada

/assets
  /css
    baetica-brand.css
    project.css
  /img
  /js

index.html
...

## Regla principal
No modificar `baetica-brand.css` para resolver una excepción de un cliente. Las particularidades deben ir en `project.css`.
