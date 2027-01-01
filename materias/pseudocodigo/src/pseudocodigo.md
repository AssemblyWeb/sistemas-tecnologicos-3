# Pseudocódigo

## ¿Qué hacemos después del diagrama?

Tenemos diferentes formas de representar una solución:

**Problema > Algoritmo > Diagrama de flujo > Pseudocódigo > Programa**

La idea es que el pseudocódigo permite escribir la lógica de una manera parecida a un lenguaje de programación, pero sin preocuparnos todavía demasiado por la sintaxis.

> *¿Qué significa pseudo-?* Viene del griego antiguo *pseûdos* (ψεῦδος), que significa «falso», «aparente» o «engañoso». En pseudocódigo, pseudo no indica un error, sino un «código aparente»: una forma de escribir la lógica de un algoritmo imitando la estructura de un lenguaje de programación, pero sin exigir la sintaxis rígida de uno real.

---

## Estructura 1: Secuencia

 Una secuencia significa que las instrucciones se ejecutan una después de otra.

Ejemplo:

```text
INICIO

    LEER sensor_nivel
    ACTIVAR bomba
    ESPERAR 5 segundos
    DESACTIVAR bomba

FIN
```

¿Qué pasa si cambio el orden? El programa funciona incorrectamente.

```text
DESACTIVAR bomba
ACTIVAR bomba
```

---

## Estructura 2: Decisión

A diferencia de la secuencia, donde todo ocurre en fila, una estructura de **decisión** permite que el programa elija qué camino tomar según el resultado de evaluar una **condición** (una pregunta que solo puede ser verdadera o falsa). Si se cumple, ejecuta un bloque; si no, ejecuta el alternativo.

```text
SI condición ENTONCES
    acción
SINO
    otra acción
FIN_SI
```

Ejemplo:

```text
SI temperatura > 30 ENTONCES
    ENCENDER ventilador
SINO
    APAGAR ventilador
FIN_SI
```

¿Qué ocurre si:

* `temperatura = 20`?
* `temperatura = 30`?
* `temperatura = 35`?

Esto permite trabajar también el concepto de **operadores de comparación**:

```text
>  Mayor
<  Menor
=  Igual
>= Mayor o igual
<= Menor o igual
```

#### Concepto de booleano (`TRUE`/`FALSE`)

Un booleano es un tipo de dato que solo puede tener uno de dos valores posibles, típicamente **TRUE** (1, ON, ALTO) o **FALSE** (0, OFF, BAJO). Este concepto es fundamental para la toma de decisiones en la lógica y la programación, ya que permite evaluar si una condición se cumple o no.

Ejemplos:

* ¿El tanque está lleno? (`TRUE`/`FALSE`)
* ¿Hay una pieza? (`TRUE`/`FALSE`)
  
#### ¿Qué tiene que ver un booleano con una decisión?

En la estructura **SI / SINO**, la máquina no «entiende» la palabra *calor*: necesita una respuesta binaria (**VERDADERO / FALSO** o **TRUE / FALSE**, equivalente a `1 / 0`, `ALTO / BAJO`, `ON / OFF`).

El **operador de comparación** hace la pregunta y el **booleano** es la respuesta que toma el desvío:

```text
temperatura = 35
  └─▶ ¿35 > 30?  ──▶ VERDADERO (TRUE)  ──▶ entra en ENTONCES (ENCENDER ventilador)
  └─▶ ¿20 > 30?  ──▶ FALSO (FALSE)      ──▶ entra en SINO     (APAGAR ventilador)
```
---

## 3. Estructura 3: Repetición

Muchas máquinas no realizan una acción una sola vez. La repiten continuamente.

Ejemplo:

```text
MIENTRAS nivel_agua < nivel_maximo HACER

    ABRIR valvula

FIN_MIENTRAS
```

El sistema puede estar haciendo:

```mermaid
flowchart TD
    A[/"Leer sensor"/] --> B{"¿Llegó al máximo?"}
    B -- "NO" --> C["Seguir llenando"]
    B -- "SÍ" --> D["Detener"]
    D --> A
    C --> A
```

Relacionarlo con sistemas reales:

* Control de temperatura.
* Control de nivel.
* Control de velocidad.
* Robots.
* Cintas transportadoras.
* Semáforos.

### El concepto de contador como variable para guardar un dato y reutilizarlo luego

Una variable es un espacio de memoria donde podemos almacenar información que puede cambiar durante la ejecución de un programa. Un contador es un tipo de variable especial que utilizamos para registrar la cantidad de veces que ocurre un evento, permitiéndonos guardar este valor para realizar cálculos, comparaciones o tomar decisiones posteriormente, como por ejemplo, detener un proceso al alcanzar un límite determinado.

```text
INICIO
    contador_autos = 0
    mientras contador_autos < 3 hacer:
        Levantar barrera
        contador_autos = contador_autos + 1
    FinMientras
FIN
```

#### Diagrama de flujo del contador

```mermaid
flowchart TD
 A([INICIO]) --> B[contador_autos = 0]
    B --> C{¿contador_autos < 3?}
    C -- SÍ → --> D[Levantar barrera]
    D --> E[contador_autos = contador_autos + 1]
    E --> C
    C -- NO → --> F([NO LEVANTAR BARRERA])
    F --> G([FIN])
    

```

### ¿Cómo funciona `contador_autos = contador_autos + 1`?

La línea `contador_autos = contador_autos + 1` suele desconcertar al principio porque **en matemática no tiene sentido** (ningún número es igual a sí mismo más uno), pero **en programación y lógica de control es una orden de actualización**.



#### La clave: `=` no es «igualdad», es «guardar en»

En pseudocódigo (y en la mayoría de los lenguajes), el signo `=` funciona como una **asignación** (como si dijeras `←`):

> *«Calculá lo que está a la derecha y guardá el resultado en la cajita de la izquierda.»*


#### ¿Qué pasa paso a paso cuando se ejecuta?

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

## 14. Actividad: del diagrama al pseudocódigo

Tomar uno de los ejercicios anteriores.

Un ventilador debe encenderse cuando la temperatura sea mayor a $30\,^\circ\text{C}$.

Primero:

```mermaid
flowchart TD
    A(["INICIO"]) --> B[/"Leer temperatura"/]
    B --> C{"¿Temperatura > 30?"}
    C -- "SÍ" --> D["Encender ventilador"]
    C -- "NO" --> E["Apagar ventilador"]
    D --> F(["FIN"])
    E --> F
    F --> B

```

Y luego:

```text
INICIO

    LEER temperatura

    SI temperatura > 30 ENTONCES
        ENCENDER ventilador
    SINO
        APAGAR ventilador
    FIN_SI

FIN
```


---

# Desafío integrador

## Situación problemática

Una fábrica posee una cinta transportadora que lleva piezas hasta una estación de empaquetado.

Cada caja puede contener **10 piezas**.

Cuando la máquina detecta una pieza, debe **aumentar un contador**.

Cuando el contador llega a 10:

* detener la cinta.
* activar una alarma sonora para indicar que la caja está llena.

Después de presionar un pulsante, el contador vuelve a cero, la alarma se apaga y la cinta puede comenzar nuevamente.


###  Antes de programar: pensar


#### Entradas

¿Qué información necesita el sistema?

Por ejemplo:

* **Sensor de pieza**
* **Pulsante**

#### Procesamiento

¿Qué debe hacer el controlador?

* **Contar piezas**
* **Comparar contador con 10**

#### Salidas

¿Qué elementos controla?

* **Motor de cinta**
* **Alarma**
* **Luz indicadora**

---

## Entregable 1: Diagrama de flujo

Cada grupo debe realizar un diagrama que incluya:

* INICIO
* Lectura del sensor
* Conteo de piezas
* Decisión: ¿llegamos a 10?
* Detención de cinta
* Activación de alarma
* Reinicio del contador
* Continuación del proceso

Una posible estructura lógica:

```mermaid
  flowchart TD
    A(["INICIO"]) --> B["Contador = 0"]
    B --> C["Encender cinta"]
    C --> D[/"Leer sensor"/]
    D --> E{"¿Hay pieza?"}
    E -- "NO" --> F["Esperar"]
    F --> D
    E -- "SÍ" --> G["Contador = Contador + 1"]
    G --> H{"¿Contador = 10?"}
    H -- "NO" --> D
    H -- "SÍ" --> I["Detener cinta"]
    I --> J["Activar alarma"]
    J --> K[/"Activar pulsante: Contador = 0"/]
    K --> L["Contador = 0"]
    L --> C
```


---

## Entregable 2: Pseudocódigo

Una posible solución más sofisticada sería:

```text
INICIO
    Contador = 0
    ENCENDER cinta

        LEER sensor_pieza

        SI sensor_pieza = ACTIVADO ENTONCES
            Contador = Contador + 1

            SI Contador >= 10 ENTONCES
                DETENER cinta
                ACTIVAR alarma
                SI pulsante_reinicio = ACTIVADO ENTONCES
                    Contador = 0
                    APAGAR alarma
                    ENCENDER cinta
                FIN_SI
            FIN_SI

            IR_A leer_sensor
        SINO
            ESPERAR
            IR_A leer_sensor
        FIN_SI
FIN
```

---

## Preguntas para hacer durante el desafío

* **Sobre las entradas:** ¿Cómo sabe el sistema que pasó una pieza?
* **Sobre el contador:** ¿Dónde guardamos la cantidad de piezas?
* **Sobre la decisión:** ¿Qué condición hace que la cinta se detenga?
* **Sobre el bucle:** ¿El sistema controla una sola pieza o todas las piezas?
* **Sobre el reinicio:** ¿Qué pasa después de llenar una caja?