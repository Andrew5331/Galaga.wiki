# Estructuras de datos utilizadas: Justificación y visualización de los datos
### 1. Balas del jugador (Cola): se decidió utilizar colas por su comportamiento FIFO (First In, First Out) y por sus operaciones offer() y poll(), lo que nos permite encolar disparos y sacar la primera bala de la cola, siendo ésta la que avanza y colisiona o desaparece.
### 2. Balas de los enemigos (Cola): se decidió utilizar colas por la misma razón que se usó en las balas del jugador.
### 3. Enemigos (ArrayList): los enemigos son objetos creados a partir de una clase, y el manejo de estos se hará mediante ArrayLists (o listas), lo que nos permite crear o destruir enemigos a voluntad.
### 4. Vidas y puntos (Variables): al ser números, es innecesario el uso de estructuras de datos.
