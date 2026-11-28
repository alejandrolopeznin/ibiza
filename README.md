# Ibiza Studio 0.34 (versión para GitHub)

La misma Ibiza Studio 0.34 auditada, dividida para que ningún archivo supere
los 25 MB y se pueda subir a GitHub desde la web. Sin cambios de funciones,
sonidos ni proyectos.

## Estructura

```
index.html                  La aplicación (1,2 MB)
assets/ibiza-piano.b64.part1  \
assets/ibiza-piano.b64.part2   | Samples del piano (33,5 MB en dos partes)
assets/ibiza-pluck.b64         | Guitarras y bajos (17,7 MB)
assets/ibiza-strings.b64       | Cuerdas (4,3 MB)
assets/ibiza-drums.b64         | Batería (1,2 MB)
```

Los samples se descargan la primera vez que suena un instrumento que los
necesita, no al abrir la página. El arranque sigue siendo ligero.

## Subirlo a GitHub

1. Crea un repositorio (vacío, sin README) en github.com/new.
2. En la página del repositorio: "uploading an existing file".
3. Arrastra la carpeta completa (o los 7 archivos manteniendo la carpeta
   `assets/`). Cada archivo está por debajo de 25 MB.
4. Commit changes.

## Verla funcionando con GitHub Pages

1. En el repositorio: Settings → Pages.
2. Source: "Deploy from a branch", Branch: `main`, carpeta `/ (root)`, Save.
3. En un par de minutos la app queda en
   `https://<tu-usuario>.github.io/<tu-repo>/`.

Ojo: una página de GitHub Pages es pública en internet aunque el repositorio
sea privado. Cualquiera con el enlace puede verla y usarla.

## Uso en tu ordenador

Al abrir `index.html` con doble clic (file://) los instrumentos de samples no
cargan, porque el navegador no deja leer archivos locales desde una página.
Sí funcionan los instrumentos de síntesis. Para usarla completa en local:

```
cd ibiza-studio
python3 -m http.server 8000
# abre http://localhost:8000
```

Para uso local directo sin servidor, sigue valiendo la versión anterior de un
solo archivo (ibiza-studio-web-0.34-auditoria.html).

## Qué se ha comprobado en esta versión

- Arranque sin descargar samples (0 peticiones a assets/, memoria JS ~4 MB).
- Los cuatro packs se descargan y montan byte a byte iguales al original
  (SHA-256 verificado), el piano en sus dos partes.
- Una nota real renderizada por instrumento: piano, cuerdas, batería,
  guitarra archtop y bajo (WAV offline con audio no nulo).
- Precarga al abrir un proyecto con pistas del banco: una sola descarga por
  pack y notas correctas.
- Abierta con file:// la app arranca y avisa del error de descarga en la
  barra de estado en vez de quedarse muda sin explicación.

Probado en Chrome de escritorio sobre HTTP local. Safari en el Mac sigue
pendiente de probar, igual que antes de la división.
