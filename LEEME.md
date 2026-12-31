# Web de Candelillaz

Guía corta para publicar y mantener la web. Este archivo no aparece en la web.

## Publicar una nota nueva

1. Entra a la carpeta `_posts` y toca **Add file › Create new file**.
2. Ponle de nombre la fecha y unas palabras del título, en minúsculas, sin tildes ni espacios. Por ejemplo `2027-01-15-pesca-en-aguas-panamenas.md`.
3. Copia la ficha de una nota ya publicada (por ejemplo, `2026-12-20-sin-dinero-para-encontrar-la-verdad.md`), cambia los datos y escribe el texto debajo.
4. Toca **Commit changes**. En uno o dos minutos la nota aparece en la web.

## La ficha de cada nota

| Línea | Para qué sirve |
|---|---|
| `title` | Titular de la nota |
| `seccion` | Sección donde aparece. Usa una de estas claves `cifras-en-contexto`, `reportaje`, `investigacion`, `opinion`, `entrevistas`, `ciencia` |
| `autor` | Clave del autor en `_data/autores.yml` |
| `antetitulo` | Línea opcional encima del titular |
| `bajada` | Resumen de una o dos oraciones |
| `imagen` | Imagen principal, por ejemplo `/imagenes/mi-grafico.png` |
| `imagen_pie` | Texto debajo de la imagen, con la fuente |
| `imagen_vertical` | Escribe `true` si la foto principal es vertical, para que no ocupe toda la pantalla |
| `imagen_en_nota` | Escribe `false` si la imagen solo debe verse en la portada y no arriba de la nota (útil cuando es un gráfico que ya está en el texto) |
| `metodologia` | Texto de la caja «Cómo hicimos esta nota» |
| `destacada` | Escribe `true` para que la nota salga grande arriba en la portada. Si ninguna nota la tiene, sale la más reciente |

Si un texto de la ficha lleva dos puntos, ponlo entre comillas.

## Imágenes y gráficos

Sube las imágenes a una carpeta dentro de `imagenes` con **Add file › Upload files**. Usa nombres sin tildes ni espacios, y fotos de máximo 1600 píxeles de ancho.

Para poner una foto con pie dentro del texto, escribe en una línea aparte

`{% include figura.html src="/imagenes/carpeta/foto.jpg" alt="Qué se ve en la foto" pie="Pie de foto. Foto de Nombre" %}`

Si la foto es vertical, agrega `vertical=true` antes de `alt`.

Los gráficos de las notas están en `_includes/graficos` y se insertan así

`{% include grafico.html id="nombre-del-archivo" titulo="Título del gráfico" fuente="Institución, encuesta" %}`

También se puede pegar el código de Datawrapper o Flourish (el que empieza con `<iframe`) en una línea aparte.

## Sumar a un colega

Abre `_data/autores.yml`, copia el bloque de `adolfo`, cámbiale la clave y los datos. El contacto es solo el usuario de Instagram, sin arroba. Si tiene foto, va en `imagenes/autores` y sale en un círculo pequeño al final de la nota.

## Cambiar el menú

Las secciones están en `_data/secciones.yml`. Si agregas una, crea también su página copiando un archivo de la carpeta `secciones`.
