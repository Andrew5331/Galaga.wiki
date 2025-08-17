# Solución Formal

## 🔹 Creación de enemigos (ArrayList)
### Java
```java
enemy.clear();
for (int i = 0; i < n; i++) {
    enemy.add(new Enemy(xInicial, yInicial)); 
}

Iterator<Bala> itJugador = balasJugador.iterator();
while (itJugador.hasNext()) {
  Bala b = itJugador.next();
  b.setY(b.getY() - 20);
  b.dibujar();
  if (b.getY() < 0) {
    itJugador.remove(); 
  }
}
balasJugador.offer(new Bala(player.x, player.y));

Iterator<Bala> itEnemy = balasEnemy.iterator();
while (itEnemy.hasNext()) {
  Bala b = itEnemy.next();
  b.setY(b.getY() + 8);
  b.dibujar();
  if (b.getY() > height) {
    itEnemy.remove();
  }
}
balasEnemy.offer(new Bala(enemy.x, enemy.y));

vidas = 3;
Iterator<Bala> itEnemy2 = balasEnemy.iterator();
while (itEnemy2.hasNext()) {
  Bala b = itEnemy2.next();
  if (colisionaEnemigo()) {
    itEnemy2.remove();  
    vidas--;             
    break;            
  }
}
if (vidas <= 0) {
    GameOver = true;
}



