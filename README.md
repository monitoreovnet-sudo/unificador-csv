# Unificador de CSV (Cloudflare Pages)

Página estática: une varios CSV uno debajo del otro (un solo encabezado) y reemplaza
las fotos incrustadas en base64 (`<img src='data:image/png;base64,...'>`) por `[IMAGEN PNG]`.
Todo corre en el navegador; no necesita Worker ni base de datos.

## Estructura
```
public/index.html   ← la app completa
```

## Desplegar

### Opción A: con GitHub (recomendado)
1. Sube esta carpeta a un repositorio de GitHub.
2. En Cloudflare: **Workers & Pages → Create → Pages → Connect to Git** y elige el repo.
3. Configuración de build:
   - Framework preset: **None**
   - Build command: *(vacío)*
   - Build output directory: `public`
4. **Save and Deploy**. Cada push vuelve a publicar.

### Opción B: subida directa
**Workers & Pages → Create → Pages → Upload assets**, y arrastra la carpeta `public`.

### Opción C: desde la terminal
```
npx wrangler pages deploy public --project-name unificador-csv
```

## Qué hace
- Detecta el separador (`;`, `,` o tabulador) y quita el BOM.
- Soporta campos entre comillas con saltos de línea y textos de varios MB.
- Si algún archivo tiene columnas distintas, las alinea por nombre y avisa.
- Salida: CSV con `;`, UTF-8 con BOM (abre bien en Excel con acentos).
- Opciones: etiqueta de la foto editable, quitar filas con ID repetido, ordenar por nombre.
