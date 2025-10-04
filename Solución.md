# Implementación en GCL y Código Original

## Creación de enemigos (ArrayList)

**Original (Java)**
```java
ArrayList<Enemy> enemy;
enemy.clear();
for (int i = 0; i < n; i++) {
    enemy.add(new Enemy(xInicial, yInicial));
}

```GCL
ArrayList<Enemy> enemy;
enemy.clear();

do i < n →
    enemy.add(new Enemy(xInicial, yInicial))
od
```

## Balas Jugador (Colas)

**Original (Java)**
```java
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

```GCL
do each bala in balasJugador →
    bala.y := bala.y - 20;
    dibujar(bala);
    if bala.y < 0 →
        eliminar(bala)
    fi
od

encolar(balasJugador, nuevaBala(player.x, player.y))
```

## Balas Enemigas (Colas)

**Original (Java)**
```java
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

```GCL
do each b in balasEnemigas →
    b.y := b.y + 8;
    dibujar(b);
    if b.y > alturaPantalla →
        eliminar(b)
    fi
od

encolar(balasEnemigas, nuevaBala(enemigo.x, enemigo.y))
```

## Sistema de vidas (Variables)

**Original (Java)**
```java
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
if (enemigoSigueVivo && PasaBorde) {
    GameOver = true;
}

```GCL
vidas := 3;

do each b in balasEnemigas →
    if colisionaEnemigo(b) →
        eliminar(b);
        vidas := vidas - 1;
        break
    fi
od

if vidas <= 0 →
    GameOver := true
[] enemigoSigueVivo ∧ PasaBorde →
    GameOver := true
fi
```
## Colisiones (Colas)

**Original (Java)**
```java
Iterator<Bala> itJugador = balasJugador.iterator();
while (itJugador.hasNext()) {
    Bala b = itJugador.next();
    for (Enemy e : enemy) {
        if (!e.destroy &&
            b.getX() > e.left() && b.getX() < e.right() &&
            b.getY() > e.top() && b.getY() < e.bottom()) {
            e.recibirDisparo();  
            itJugador.remove();  
            break;                    
        }
    }
}

Iterator<Bala> itEnemy = balasEnemy.iterator();
while (itEnemy.hasNext()) {
    Bala b = itEnemy.next();
    if (b.getX() > player.left() && b.getX() < player.right() &&
        b.getY() > player.top() && b.getY() < player.bottom()) {
        itEnemy.remove(); 
        vidas--;           
        break;            
    }
}

```GCL
-- Colisiones de balas del jugador contra enemigos
do each b in balasJugador →
    do each e in enemigos →
        if (¬e.destruido) ∧ 
           (b.x > e.left() ∧ b.x < e.right()) ∧ 
           (b.y > e.top() ∧ b.y < e.bottom()) →
               e.recibirDisparo();
               eliminar(b);
               break
        fi
    od
od

-- Colisiones de balas enemigas contra el jugador
do each b in balasEnemigas →
    if (b.x > player.left() ∧ b.x < player.right()) ∧ 
       (b.y > player.top() ∧ b.y < player.bottom()) →
           eliminar(b);
           vidas := vidas - 1;
           break
    fi
od
```