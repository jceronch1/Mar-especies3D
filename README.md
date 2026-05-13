# Mar Especies 3D

Aplicacion web educativa para explorar 14 especies marinas con modelos 3D,
fichas visuales, anatomia, habitats y comparacion entre animales.

![Interfaz principal](app-assets/mockups/interfaz_app_mar_especies.png)

## Video tutorial

En este video explicativo se muestra, paso a paso, como crear una app web
educativa en 3D:

[![Video tutorial: crear una app web educativa en 3D](https://img.youtube.com/vi/B39YWqSmwxI/hqdefault.jpg)](https://youtu.be/B39YWqSmwxI?si=qGOro4EKaPVqTLxh)

[Ver video en YouTube](https://youtu.be/B39YWqSmwxI?si=qGOro4EKaPVqTLxh)

## Que incluye

- Visor 3D interactivo para modelos `.glb`.
- Galeria educativa con anatomia y ficha visual de cada especie.
- Comparador de dos especies lado a lado.
- Panel de detalles: grupo, respiracion, movimiento, alimentacion,
  reproduccion, tamano, habitat y conservacion.
- Notas ecologicas y datos curiosos.
- Botones para rotar, aislar, reiniciar vista, capturar PNG y descargar el
  modelo 3D.

![Vista de fichas](imagenes-detalles/_vista_previa_detalles.png)

## Especies incluidas

Delfin, tortuga marina, pez payaso, manta raya, medusa, pez leon,
caballito de mar, dragon azul, estrella de mar, morena cinta azul, nautilus,
pez cirujano azul, pez loro y pez mandarin.

![Miniaturas](app-assets/_preview/preview_miniaturas.png)

## Descargar el proyecto

Opcion 1: desde GitHub

1. Abre este repositorio en GitHub.
2. Haz clic en `Code`.
3. Selecciona `Download ZIP`.
4. Descomprime la carpeta descargada.

Opcion 2: con Git

```bash
git clone https://github.com/jceronch1/Mar-especies3D.git
cd Mar-especies3D/app
```

## Como usar la app

Necesitas tener Node.js instalado. Descargalo desde:

https://nodejs.org

Luego abre una terminal dentro de la carpeta `app` y ejecuta:

```bash
npm start
```

Cuando aparezca el mensaje `Accepting connections at http://localhost:5173`,
abre el navegador en:

```text
http://localhost:5173/app/
```

Para detener el servidor, vuelve a la terminal y presiona `Ctrl + C`.

## Alternativas de ejecucion

Desde la carpeta `app` tambien puedes ejecutar:

```bash
npm run start:py
```

o:

```bash
npm run start:node
```

La app debe servirse con un servidor local. No abras `index.html` con doble
clic, porque el visor 3D puede no cargar correctamente los modelos `.glb`.

![Anatomia](app-assets/_preview/preview_anatomia.png)

## Estructura

```text
Mar-especies3D/
|-- animales-3D/         # modelos .glb
|-- app-assets/          # logo, iconos, miniaturas, habitats y anatomia
|-- imagenes-detalles/   # fichas visuales por especie
|-- jpg/                 # imagenes base
|-- png-transparentes/   # imagenes sin fondo
|-- app/                 # aplicacion web
|   |-- index.html
|   |-- package.json
|   |-- README.md
|   |-- css/styles.css
|   `-- js/
|       |-- data.js
|       `-- app.js
`-- COMO_EJECUTAR.txt
```

## Notas

La aplicacion es estatica: no necesita backend ni base de datos. Los datos
educativos estan en `app/js/data.js` y los recursos se cargan desde las
carpetas locales del proyecto.
