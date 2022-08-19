``` js
function setup() {
  cv = createCanvas(400, 400);

  angleMode(DEGREES);
  background(100);
  noStroke();
  fill(0, 255, 0);
  push();
  translate(100, 200);
  rotate(45);
  rect(0, 0, 50, 50); // esta dibujado en la coordenada 0, 0, que con el translate(), cambiamos a (100, 200) 
  pop();

  fill(255, 255, 0);
  rect(0, 0, 50, 50); // el translate que pusimos antes, como está dentro del push() y el pop() no afecta a esta figura, por lo cual, en este punto del programa, la coordenada (0,0) sigue estando en la esquina superior izquierda 
}
```