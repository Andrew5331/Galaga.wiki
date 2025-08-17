### Processing
1. Descargar e instalar processing<br>
2. Descargar una imagen de nave que quieras y llamarla Galaga-Transparent-PNG (debe ser un PNG)<br>
3. Copiar y pegar el siguiente código en un nuevo proyecto<br>
4. Correr el código y disfrutar<br>
```java
PImage naveImg;
float naveX, naveY;
float velocidad;
boolean moviendoIzquierda = false;
boolean moviendoDerecha = false;
void setup() {
  fullScreen();
  imageMode(CENTER);
  naveX = width / 2;
  naveY = height * 0.9;
  velocidad = 10;
  naveImg = loadImage("Galaga-Transparent-PNG.png");
}
void draw() {
  background(0);
  image(naveImg, naveX, naveY, 64, 64);
  moverNave();
}
void moverNave() {
  if (moviendoIzquierda && naveX > 64) {
    naveX -= velocidad;
  }
  if (moviendoDerecha && naveX < width - 64) {
    naveX += velocidad;
  }
}
void keyPressed() {
  if (key == 'a' || key == 'A' || keyCode == LEFT) {
    moviendoIzquierda = true;
  }
  if (key == 'd' || key == 'D' || keyCode == RIGHT) {
    moviendoDerecha = true;
  }
}
void keyReleased() {
  if (key == 'a' || key == 'A' || keyCode == LEFT) {
    moviendoIzquierda = false;
  }
  if (key == 'd' || key == 'D' || keyCode == RIGHT) {
    moviendoDerecha = false;
  }
}
```
