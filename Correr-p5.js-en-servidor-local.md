## Contenido de este documento
* Pasos generales para correr p5.js en servidor local
* Explicación detallada de algunos de los pasos 

# Pasos generales para correr p5.js en servidor local
A continuación se presentan los pasos necesarios para configurar un entorno de trabajo que nos permita desarrollar proyectos basados en la librería p5.js, y que servirá también para empezar a desarrollar cualquier proyecto web. Algunos de los pasos están descritos de una manera muy resumida en esta sección, por lo cual algunos de ellos se explican de una forma más detallada más abajo.

En las siguientes dos tablas está el resumen de todos los pasos. **Los pasos del 1 al 4 solo se realizan una vez**, ya que tienen que ver con la configuración del computador. **Desde el paso 5 en adelante, son pasos que se realizan cada vez que empezamos un proyecto desde cero** usando p5.js y lo queremos visualizar en el navegador web.

### Pasos que se realizan una sola vez 

| No. | Propósito | Windows | Mac | 
| --- | --- | --- | --- |
| 1       | Descargar e instalar el editor de código | Visual Studio Code | Visual Studio Code |
| 2       | Descargar e instalar la aplicación de línea de comandos | si (ConEMU) | no |
| 3       | Descargar e instalar Node.js | si | si |
| 4 opción A   | Instalar servidor local | `npm install -g node-static` (usando ConEMU) | `sudo npm install http-server g` (usando Terminal) |
| 4 opción B   | Correr servidor "sin instalarlo" |   | `npx http-server` |

### Pasos que se realizan en cada proyecto 
| No. | Propósito | Windows | Mac | 
| --- | --- | --- | --- |
| 5, 6 y 7  | Crear una carpeta que contenga todos los archivos del proyecto (sitio web) | `index.html` y `sketch.js`  | `index.html` y `sketch.js` |
| 8   | Ir a la ubicación de la carpeta usando línea de comando | `cd` seguido de la ruta de la carpeta (ej. `cd /Usuadio/Documents/playground`, usando ConEmu) | `cd` seguido de la ruta de la carpeta (ej. `cd /Usuadio/Documents/playground`, usando Terminal) |
| 8.1  | Correr página en servidor local | `static` (usando ConEMU) | `http-server` (si el paso 4 opción A, funcionó) o si no, `npx http-server` (usando Terminal en cualquiera de los casos) |


1. Descargar e instalar [**Visual Studio Code**](https://code.visualstudio.com/).<br/>_|editor de código|_
2. Para **Windows**, descargar e instalar [**conEMU**](https://conemu.github.io/).<br/>_|emulador de términal de código|_. Para **Mac**, no debes descargar nada en este paso, puedes usar la aplicación **Terminal**, que viene instalada. 
3. Descargar e instalar [**Node.js**](https://nodejs.org/es/).<br/>_|entorno de ejecución para javascript|_. Esto incluye **npm** que es un _|gestor de paquetes de instalación de programas|_
4. Instalar servidor local.<br/>_|necesario para correr una página desde el servidor local|_. Para **Windows**, instalar **node-static** usando conEMU, escribiendo en la línea de comando la instrucción `npm install -g node-static`. Asegúrate de iniciar conEMU como admin. Para **Mac**, usando Terminal escribir `sudo npm install http-server g` y luego ingresar el password del usuario administrador. Si en **Mac** no conoces el password este paso podrías saltarlo y correr el sitio web desde el servidor local de otra manera. Para esto revisa la explicación detallada más abajo en el apartado "Instalar servidor local (node-static para Windows y http-server para Mac)". Si quieres ver la explicación detallada de esta paso ve [aquí](https://github.com/jaimander/ND-Programacion-Creativa/wiki/Correr-p5.js-en-servidor-local#4-instalar-servidor-local-node-static-para-windows-y-http-server-para-mac).

5. Crear una [carpeta] para el proyecto (ej. "playground"). 
6. Crear un archivo `index.html` dentro de la carpeta "playground". <br/>_|en este archivo se llama la librería de p5.js_ (`<script src="https://cdn.jsdelivr.net/npm/p5@1.4.1/lib/p5.js"></script>`) _y el archivo_ `sketch.js` (`<script src="sketch.js"></script>`)_|_ Revisa este paso (6) y el paso 7 [aquí](https://github.com/jaimander/ND-Programacion-Creativa/wiki/Correr-p5.js-en-servidor-local#5-6-y-7-crear-mi-primer-proyecto-de-p5js-sin-usar-el-editor-web-de-p5js).
7. Crear un archivo `sketch.js` dentro de la carpeta "playground". <br/> _|este archivo va a contener el código que determina qué es lo que se va a mostrar en la página (formas, textos, interacción, etc.).|_
8. Iniciar el servidor local desde la carpeta del proyecto. <br/> En **Windows** usando **conEMU** y en **Mac** usando **Terminal**. Debes ir mediante el comando `cd` a la dirección local de la carpeta desde la terminal (ej. `cd /Documents/playground`) y luego de estar en la ubicación indicada, escribir para **Windows** la palabra `static` para **Mac**, `http-server`.
9. Visualizar desde el sitio web que está corriendo en el servidor local.<br/>Podrás acceder al servidor desde tu navegador a través de una dirección similar a `https://127.0.0.1:8080` o `https://127.0.0.1:5500` en **Windows**, o en **Mac** en `https://157.253.27.193:8080` (si no aparece nada, asegurate de borrar las cookies y el caché y volver a actualizar la página del navegador `CTRL+SHIFT+R` en **Windows**, y `CMD⌘+SHIFT+R`, en **Mac**).

# Explicación detallada de algunos de los pasos mencionados 
Los pasos descritos a continuación no se realizan necesariamente en el orden en cual se presentan. Hay pasos que no se detallan aquí, pero sí se mencionan en el resumen previo. En esta sección se presentan unicamente los pasos de mayor complejidad.

### (4) Instalar servidor local (node-static para Windows y http-server para Mac)
1. Desde Windows abrir **conEMU** como administrador. En Mac abrir **Terminal**.
2. En Windows, escribir `npm install -g node-static` y oprimir `ENTER`. Para Mac, usando Terminal escribir `sudo npm install http-server g` y luego ingresar el password. En Mac si no conoces el password que te pide, puedes hacerlo de otra forma, sin necesidad de instalar http-server. En Mac, cuando quieras correr un sitio web localmente (o ver en funcionamiento un archivo `index.html`, que es casi lo mismo), escribe `npx http-server` y luego arrastra la carpeta del sitio web para que automáticamente reconozca la ruta de la carpeta, y luego omprime `ENTER`. 
3. Esto ya te permitirá ejecutar código javascript desde servidor local.

### Verificar que Node.js esté instalado correctamente
1. Desde Windows abrir **conEMU** como administrador. En Mac abrir **Terminal**.
2. Escribir `node -v` y oprimir `ENTER`
3. Debe aparecer el número de la versión de Node instalada (ej. '`v18.6.0`').

### (5) Crear una carpeta para el proyecto
1. Esta carpeta se puede crear en cualquier ubicación del equipo. Esa carpeta puede llamarse de cualquier manera. Te invito a nombrar esa carpeta como "playground", ya que será nuestro espacio para experimentar con un espiritu de juego, como cuando un niño juega con barro sin preocuparse si se ensucia o no. 
2. Si sigues la sugerencia anterior, la dirección de la carpeta será similar a `C:\Users\Usuario\Documents\playground`

### (5, 6 y 7) Crear mi primer proyecto de p5.js sin usar el [editor web de p5.js](https://editor.p5js.org/)
1. Abrir **Visual Studio Code**.
2. Ir a [File] y seleccionar la opción [New Text File].
3. En la primera línea del documento de texto debe aparecer el texto `select a language`. Haz clic allí. 
4. Debe aparecerte una lista de los lenguajes de programación disponibles. Selecciona **HTML**.
5. Pega el siguiente texto allí:

``` html
<html>
  <head>
    <script src="https://cdn.jsdelivr.net/npm/p5@1.4.1/lib/p5.js"></script>
    <script src="sketch.js"></script>
  </head>
  <body>
    <main></main>
  </body>
</html>
```
Aquí se están haciendo dos cosas: 1) llamar a la librería de **p5.js** para tener acceso a todas sus funciones (`<script src="https://cdn.jsdelivr.net/npm/p5@1.4.1/lib/p5.js"></script>`) y 2) llamar al archivo `sketch.js` (`<script src="sketch.js"></script>`), que será donde jugaremos propiamente con código de programación.

6. Guarda el archivo como `index.html` en la carpeta que llamamos "playground".
7. Ahora debes hacer algo similar, para crear el archivo sketch.js. Ve a [File] y selecciona la opción [New Text File].
8. En la primera línea del documento de texto debe aparecer el texto `select a language`. Selecciona **Java Script**.
9. Pega el siguiente texto allí:
``` js
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  noStroke();
  fill(0, 255, 0);
  ellipse(200, 200, 100, 100);
  fill(0);
  textSize(40);
  textAlign(CENTER, CENTER);
  text(':-)', 200, 200);
}
```

Por ahora no entraré en detalle sobre qué es lo que está sucediendo en este código.

10. Guarda el archivo como `sketch.js` en la carpeta que llamos "playground" (o la carpeta de tu proyecto). En esta carpeta por ahora debe haber dos archivos: `index.html` y `sketch.js`.
11. Puedes probar el resultado abriendo el archivo index.html desde tu **navegador web**. Esto no significa que estemos corriendo la página web desde el servidor local, ya que para eso debe hacerse otro proceso. Sin embargo, para efectos prácticos, podemos verificar el resultado rapidamente de esta manera, ya que el código que tenemos en el archivo sketch.js es sencillo, y puede funcionar ser visualizado sin problema de este modo.
12. Deberías ver algo como esto:

![Esta es una imagen](https://github.com/jaimander/nd-programacioncreativa/blob/main/docs/sketch-directo.jpg)

### (8 y 9) Correr el proyecto desde el servidor local
1. Desde Windows abrir **conEMU** como administrador. En Mac abrir **Terminal**.
2. Por esta vez, si en la consola hay información anterior, te sugiero limpiar para que no te abrumes. No debes hacerlo siempre pero por ahora te sugiero que lo hagas. Escribe `cls` (en Windows) o `clear` (en Mac) y oprime `ENTER`
3. Debes acceder a la ubicación de la carpeta poniendo la ruta del directorio. Para acceder a una ubicación escribe `cd` seguido de la dirección, que puede ser algo similar a `cd Documents/playground` y oprime `ENTER`
4. En Windows escribe `static` y oprime `ENTER`. En Mac escribe `http-server` y oprime `ENTER`. Debería aparecer un mensaje indicando la dirección del servidor local, algo similar a `https://127.0.0.1:8080` o `https://127.0.0.1:5500` o `https://157.253.27.193:8080` en Mac.
5. Podrás acceder al servidor desde tu navegador a través de la dirección indicada en la terminal, similar a `https://127.0.0.1:8080` o `https://127.0.0.1:5500` (si no aparece nada, asegurate de borrar las cookies y el caché y volver a actualizar la página del navegador `CTRL+R`).
6. Deberías ver algo como esto:

![Esta es una imagen](https://github.com/jaimander/nd-programacioncreativa/blob/main/docs/sketch-servidor.JPG)

En apariencia es exactamente lo mismo. El cambio más evidente lo podrás notar en la dirección de la página. Es posible que para algunos codigos que integren distintas funcionalidades la única manera de que se ejecuten correctamente sea a través del servidos local.

**Nota:** Si quieres subir el proyecto a la web puedes ver esta otra guía: [Subir a la web un proyecto de p5.js usando GitHub](https://github.com/jaimander/ND-Programacion-Creativa/wiki/Subir-a-la-web-un-proyecto-de-p5.js-usando-GitHub)