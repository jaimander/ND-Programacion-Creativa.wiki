``` js
function setup() {
  cv = createCanvas(400, 400);
  
// rectángulo verde
  angleMode(DEGREES);
  background(100);
  noStroke();
  fill(0, 255, 0);
  push();
  translate(100, 200);
  rotate(45);
  rect(0, 0, 50, 50); // este rectángulo está siendo dibujado en la coordenada (0, 0), la cual, con el translate(), cambiamos a (100, 200) 
  pop();

// rectángulo amarillo
  fill(255, 255, 0);
  rect(0, 0, 50, 50); // el translate() que pusimos antes (translate(100, 200)), como está dentro del push() y el pop(), no afecta a este rectángulo amarillo. En este punto del programa, la coordenada (0,0) sigue estando en la esquina superior izquierda 
}
```

```js
function setup() {
    createCanvas(400, 300);
    background(40);

    /*
    for(let i = 0; i < width; i+= 40){
      line(i, 100, i, 200);
      console.log(i);
    }
    */
  }
  
  function draw() {

    // lineas blancas
    stroke(255);
    strokeWeight(1);
    line(0, 100, 120, 200); 
    strokeWeight(2);
    line(80, 100, 120, 200); 
    strokeWeight(3);
    line(160, 100, 120, 200); 
    strokeWeight(4);
    line(240, 100, 120, 200); 
    strokeWeight(5);
    line(320, 100, 120, 200); 
    strokeWeight(6);
    line(400, 100, 120, 200); 

    // lineas amarillas
    stroke(255, 255, 0);  
    /*
    strokeWeight(1);
    line(40, 100, 40, 200);  
    strokeWeight(2);
    line(120, 100, 120, 200); 
    strokeWeight(3);
    line(200, 100, 200, 200); 
    strokeWeight(4);
    line(280, 100, 280, 200);
    strokeWeight(5);
    line(360, 100, 360, 200); */

    let grosor = 1;

    for(let i = 0; i < width; i+= 80){
      let x = i+40;
      strokeWeight(grosor);
      line(x, 100, x, 200);
      grosor++;
      console.log(grosor);
      //console.log(i);
    }
  }
```