### ¿Cómo funciona `contador_autos = contador_autos + 1`?

La línea `contador_autos = contador_autos + 1` suele desconcertar al principio porque **en matemática no tiene sentido** (ningún número es igual a sí mismo más uno), pero **en programación y lógica de control es una orden de actualización**.

---

#### 1. La clave: `=` no es «igualdad», es «guardar en»

En pseudocódigo (y en la mayoría de los lenguajes), el signo `=` funciona como una **asignación** (como si dijeras `←`):

> *«Calculá lo que está a la derecha y guardá el resultado en la cajita de la izquierda.»*

---

#### 2. ¿Qué pasa paso a paso cuando se ejecuta?

En el ejemplo del cuaderno, arrancamos con `contador_autos = 0` y repetimos mientras `contador_autos < 3`:

1. **Leer el valor actual** (lado derecho): se mira cuánto vale hoy `contador_autos`.
2. **Sumar 1**: se le agrega `1` a ese valor.
3. **Sobrescribir la variable** (lado izquierdo): se borra el valor viejo y se guarda el nuevo.

| Vuelta del bucle | Valor al entrar (`< 3`?) | Acción | Cálculo (`contador_autos + 1`) | Nuevo valor guardado |
| :--- | :--- | :--- | :--- | :--- |
| 1.ª | `0` (Sí) | Levantar barrera | `0 + 1` | `1` |
| 2.ª | `1` (Sí) | Levantar barrera | `1 + 1` | `2` |
| 3.ª | `2` (Sí) | Levantar barrera | `2 + 1` | `3` |
| — | `3` (No) | Sale del `MIENTRAS` | — | Se mantiene en `3` |

---

#### 3. Analogías que funcionan bien en clase

* **La pizarra / cajita con etiqueta:** imaginá una caja rotulada `contador_autos`. Cuando pasa un auto, el operario lee el número escrito, lo tacha, suma 1 y anota el resultado nuevo.
* **El clicómetro de entrada:** cada vez que entra alguien, el visor no «compara ecuaciones»; suma un clic al número que ya mostraba.

---

#### 4. Dos errores típicos para revisar con el grupo

* **Olvidar inicializar en `0`:** si no sabés desde dónde empezás a contar, el primer cálculo no tiene base.
* **Olvidar la línea `contador_autos = contador_autos + 1`:** si no aumenta, `contador_autos` queda en `0` para siempre y el `MIENTRAS` se vuelve un **bucle infinito** (la barrera no deja de levantarse).