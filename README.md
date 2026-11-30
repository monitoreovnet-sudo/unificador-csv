# Unificador de CSV (Cloudflare Pages)

Pagina estatica: une varios CSV uno debajo del otro (un solo encabezado) y reemplaza
las fotos incrustadas en base64 (`<img src='data:image/png;base64,...'>`) por `[IMAGEN PNG]`.
Todo corre en el navegador; no necesita Worker ni base de datos.
Con la imagen corporativa de vnet (morado #450099, magenta #D100FF, tipografia Montserrat).

## Estructura
```
public/
  index.html
  assets/
    vnet-white.png   <- logo blanco (cabecera)
    vnet-color.png   <- logo a color (disponible)
    atc-logo.png     <- Gerencia General de ATC (pie)
    favicon.png
```

## Desplegar

### Con GitHub (recomendado)
1. Sube esta carpeta a un repositorio de GitHub.
2. En Cloudflare: **Workers & Pages -> Create -> Pages -> Connect to Git** y elige el repo.
3. Configuracion de build:
   - Framework preset: **None**
   - Build command: *(vacio)*
   - Build output directory: `public`
4. **Save and Deploy**. Cada push vuelve a publicar.

### Desde la terminal
```
npx wrangler pages deploy public --project-name unificador-csv
```

## Que hace
- Detecta el separador (`;`, `,` o tabulador) y quita el BOM.
- Soporta campos entre comillas con saltos de linea y textos de varios MB.
- Si algun archivo tiene columnas distintas, las alinea por nombre y avisa.
- Salida: CSV con `;`, UTF-8 con BOM (abre bien en Excel con acentos).
- Opciones: etiqueta de la foto editable, quitar filas con ID repetido, ordenar por nombre.
