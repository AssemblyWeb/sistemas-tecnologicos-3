# Lógica de control, diagramas de flujo y pseudocódigo

## 1. ¿Cómo hacemos que una máquina "piense"?

### ¿Cómo hacemos para que una máquina tome una decisión?

* Un tanque se llena y una bomba debe detenerse.
* Un ventilador se enciende cuando hace mucho calor.
* Una barrera se levanta cuando llega un auto.
* Una máquina debe detenerse cuando detecta una pieza.
* Una luz se enciende cuando alguien entra a una habitación.

**¿La máquina "sabe" qué tiene que hacer?**

### Concepto central

Un sistema automático puede pensarse de esta manera:

**ENTRADA → PROCESAMIENTO → SALIDA**

Por ejemplo:

**Sensor de temperatura → Controlador → Ventilador**

* **Entrada:** información que recibe el sistema.
* **Procesamiento:** decisión que toma el controlador.
* **Salida:** acción que realiza el sistema.

### Ejemplo cotidiano

Un termostato:

* **Entrada:** temperatura.
* **Procesamiento:** ¿la temperatura es demasiado alta?
* **Salida:** encender o apagar calefacción/ventilación.

---

## 2. Control manual vs. control automático

| Control manual | Control automático |
| :--- | :--- |
| Una persona toma la decisión | El sistema toma la decisión |
| La persona observa la situación | Un sensor obtiene información |
| La persona acciona un elemento | Un actuador realiza la acción |
| Ej.: encender una bomba con un interruptor | Ej.: bomba controlada por sensores |

**¿Qué tendría que agregarle a un sistema manual para convertirlo en automático?**

Sensor + controlador + actuador

Por ejemplo:

Sensor de nivel → Arduino/PLC → Relé → Bomba

### Flujo de control: sensor de nivel → bomba

> **[Diagrama de conexión]:**  
> **Sensor de nivel** (conectado a un tanque con agua) → **Arduino / PLC** (5V DC / 12V) → **Relé 12V** (conectado a la red eléctrica de 220V CA) → **Bomba de agua** (conectada al tanque de agua).

*Un PLC (por sus siglas en inglés, Programmable Logic Controller, o Controlador Lógico Programable).*

---

## 3. ¿Qué es un algoritmo?

Un algoritmo es un conjunto de instrucciones ordenadas que permiten resolver un problema o realizar una tarea.

**¿Cómo prepararía un mate?**

Poner yerba > Calentar agua > Poner agua > Tomar mate.

Aparecen problemas:

* ¿Cuánta yerba?
* ¿Dónde pongo el agua?
* ¿El agua debe hervir?
* ¿Qué hacemos si está muy caliente?
* ¿Qué hacemos cuando se termina?

Esto permite introducir una idea importante:

### Un algoritmo debe ser:

* Ordenado
* Claro
* Preciso
* Finito
* Sin ambigüedades

---

## 4. Actividad: "Programemos a un humano"

Un alumno será el robot y el otro será el programador.

El programador debe darle instrucciones al "robot" para realizar una tarea sencilla.

Por ejemplo:

> "Tomá el marcador y escribí tu nombre en el pizarrón."

El alumno que hace de robot debe interpretar literalmente las instrucciones.

Si el compañero dice:

> "Andá hasta el pizarrón."

El robot puede preguntar:

> "¿Cuántos pasos?"

Esto permite demostrar que una instrucción que para una persona parece obvia puede ser **ambigua para una máquina**.

**Moraleja:** La verdadera inteligencia de un programador no reside en la complejidad de su código, sino en su capacidad para descomponer la realidad en instrucciones tan claras y exactas que, incluso para una máquina, no exista margen de error.

---

## 5. Actividad técnica: control de un tanque

Tenemos un tanque que queremos llenar automáticamente.

Tenemos:

* Sensor de nivel bajo.
* Sensor de nivel alto.
* Bomba.
* Controlador.

La lógica buscada podría ser:

* SI el tanque está vacío
  * ENCENDER bomba
* SI el tanque está lleno
  * APAGAR bomba

**Preguntar:**

* ¿Qué pasa si no tenemos sensor?
* ¿Cómo sabe el sistema cuándo detenerse?
* ¿Qué pasa si el sensor falla?

Esto empieza a introducir el pensamiento de **condiciones y decisiones**.