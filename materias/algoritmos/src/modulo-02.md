# Conceptos de sistemas embebidos y sensores

¿Dónde hay computadoras que no parecen computadoras? ¿Cuántos sistemas con “inteligencia” usamos antes de llegar a la escuela?

| Dispositivo | Clasificación | Motivo |
| :--- | :--- | :--- |
| **Microondas** | Sistema Embebido | Función única, dedicada y específica. |
| **Lavarropas** | Sistema Embebido | Función dedicada y autónoma. |
| **Semáforo** | Sistema Embebido | Ejecuta una secuencia lógica fija y dedicada. |
| **Ascensor** | Sistema Embebido | Operación dedicada al control del movimiento. |
| **Aire acondicionado** | Sistema Embebido | Control de temperatura con lógica fija. |
| **Reloj digital** | Sistema Embebido | Función específica de medición de tiempo. |
| **Impresora** | Sistema Embebido | Función dedicada a la gestión de impresión. |
| **Router Wi-Fi** | Sistema Embebido | Función dedicada a la gestión de red. |
| **Alarma** | Sistema Embebido | Función específica de monitoreo y alerta. |
| **Automóvil** | Sistema Embebido* | Contiene múltiples sistemas embebidos (ej. ABS). |
| **Celular** | Computadora General | Ejecuta un número indeterminado de aplicaciones generales. |
| **Smart TV** | Computadora General | Capacidad de ejecutar sistemas operativos y diversas apps. |

> *\*Nota: El automóvil se clasifica aquí como un sistema embebido porque, aunque es complejo, su operación central se basa en múltiples unidades de control (sistemas embebidos) dedicadas a tareas específicas como el frenado o la inyección.*

---

## Definición de Sistema Embebido

Un **Sistema Embebido** (o sistema integrado) es una combinación de hardware electrónico (procesadores, memorias, sensores, actuadores) y software especial denominado *firmware*, concebida para ejecutar una función única, dedicada y específica de forma autónoma.

A diferencia de una computadora personal (PC) o un smartphone —diseñados para ejecutar un número indeterminado de aplicaciones generales—, un sistema embebido vive "dentro" del objeto que controla. Su universo empieza y termina en las fronteras del circuito impreso: procesa entradas físicas locales (la pulsación de un botón, la temperatura de un motor), aplica un algoritmo lógico y genera una respuesta física (activar un relé, girar un motor, encender un LED).

### ¿Computadora común o sistema embebido?

| Característica | Computadora de propósito general / PC | Sistema embebido |
| :--- | :--- | :--- |
| **Objetivo** | Realiza muchas tareas diferentes. | Está diseñado para realizar una tarea específica y dedicada. |
| **Software** | El usuario puede instalar y ejecutar diferentes programas. | Normalmente ejecuta un software o programa determinado. |
| **Interfaz de usuario** | Generalmente utiliza teclado, pantalla, mouse, etc. | Puede no tener una interfaz visible para el usuario. |
| **Multitarea** | Puede ejecutar varios programas al mismo tiempo. | Generalmente se concentra en una función específica. |
| **Consumo y tamaño** | Mayor consumo de energía y tamaño más grande. | Muy bajo consumo y tamaño compacto. |
| **Sistema operativo** | Windows, Linux, macOS, entre otros. | Puede funcionar sin sistema operativo (*bare-metal*) o utilizar un RTOS. |
| **Costo** | Generalmente más alto. | Bajo o muy bajo, dependiendo del dispositivo. |
| **Ejemplos** | PC de escritorio, notebook. | Arduino, ESP32, lavarropas automático, microondas, sistema de alarma. |

---

## Estructura lógica de un sistema embebido

```mermaid
flowchart LR
    A[ENTRADA] --> B[PROCESAMIENTO] --> C[SALIDA]
# Conceptos de sistemas embebidos y sensores

¿Dónde hay computadoras que no parecen computadoras? ¿Cuántos sistemas con “inteligencia” usamos antes de llegar a la escuela?

| Dispositivo | Clasificación | Motivo |
| :--- | :--- | :--- |
| **Microondas** | Sistema Embebido | Función única, dedicada y específica. |
| **Lavarropas** | Sistema Embebido | Función dedicada y autónoma. |
| **Semáforo** | Sistema Embebido | Ejecuta una secuencia lógica fija y dedicada. |
| **Ascensor** | Sistema Embebido | Operación dedicada al control del movimiento. |
| **Aire acondicionado** | Sistema Embebido | Control de temperatura con lógica fija. |
| **Reloj digital** | Sistema Embebido | Función específica de medición de tiempo. |
| **Impresora** | Sistema Embebido | Función dedicada a la gestión de impresión. |
| **Router Wi-Fi** | Sistema Embebido | Función dedicada a la gestión de red. |
| **Alarma** | Sistema Embebido | Función específica de monitoreo y alerta. |
| **Automóvil** | Sistema Embebido* | Contiene múltiples sistemas embebidos (ej. ABS). |
| **Celular** | Computadora General | Ejecuta un número indeterminado de aplicaciones generales. |
| **Smart TV** | Computadora General | Capacidad de ejecutar sistemas operativos y diversas apps. |

> *\*Nota: El automóvil se clasifica aquí como un sistema embebido porque, aunque es complejo, su operación central se basa en múltiples unidades de control (sistemas embebidos) dedicadas a tareas específicas como el frenado o la inyección.*

---

## Definición de Sistema Embebido

Un **Sistema Embebido** (o sistema integrado) es una combinación de hardware electrónico (procesadores, memorias, sensores, actuadores) y software especial denominado *firmware*, concebida para ejecutar una función única, dedicada y específica de forma autónoma.

A diferencia de una computadora personal (PC) o un smartphone —diseñados para ejecutar un número indeterminado de aplicaciones generales—, un sistema embebido vive "dentro" del objeto que controla. Su universo empieza y termina en las fronteras del circuito impreso: procesa entradas físicas locales (la pulsación de un botón, la temperatura de un motor), aplica un algoritmo lógico y genera una respuesta física (activar un relé, girar un motor, encender un LED).

### ¿Computadora común o sistema embebido?

| Característica | Computadora de propósito general / PC | Sistema embebido |
| :--- | :--- | :--- |
| **Objetivo** | Realiza muchas tareas diferentes. | Está diseñado para realizar una tarea específica y dedicada. |
| **Software** | El usuario puede instalar y ejecutar diferentes programas. | Normalmente ejecuta un software o programa determinado. |
| **Interfaz de usuario** | Generalmente utiliza teclado, pantalla, mouse, etc. | Puede no tener una interfaz visible para el usuario. |
| **Multitarea** | Puede ejecutar varios programas al mismo tiempo. | Generalmente se concentra en una función específica. |
| **Consumo y tamaño** | Mayor consumo de energía y tamaño más grande. | Muy bajo consumo y tamaño compacto. |
| **Sistema operativo** | Windows, Linux, macOS, entre otros. | Puede funcionar sin sistema operativo (*bare-metal*) o utilizar un RTOS. |
| **Costo** | Generalmente más alto. | Bajo o muy bajo, dependiendo del dispositivo. |
| **Ejemplos** | PC de escritorio, notebook. | Arduino, ESP32, lavarropas automático, microondas, sistema de alarma. |

---

## Estructura lógica de un sistema embebido

```mermaid
flowchart LR
    A[ENTRADA] --> B[PROCESAMIENTO] --> C[SALIDA]
```

### 1. Entrada
Es la información que recibe el sistema.

* Botón.
* Sensor de temperatura.
* Sensor de luz.
* Micrófono.
* Sensor de movimiento.

### 2. Procesamiento
Un controlador interpreta la información y toma una decisión según un programa.

* Microcontrolador.
* Arduino.
* ESP32.
* PLC, según el contexto industrial.

### 3. Salida
Es la acción que realiza el sistema.

* Encender un LED.
* Activar un motor.
* Emitir un sonido.
* Mostrar información.
* Encender una calefacción.

---

## Ejemplo: iluminación automática

*¿Cómo funcionaría una luz que se enciende automáticamente cuando oscurece?*

```mermaid
flowchart LR
    A[Sensor de luz] --> B[Microcontrolador] --> C[Lámpara]
```

Y luego agregá el programa:

* **SI** hay poca luz → encender lámpara
* **SI** hay suficiente luz → apagar lámpara

Podés escribirlo como pseudocódigo:

```text
SI luz < nivel_mínimo
    encender luz
SINO
    apagar luz
```

> **Idea fundamental:** El hardware permite interactuar con el mundo físico y el software define cómo debe comportarse el sistema.

---

## ¿Qué hay dentro de un sistema embebido?

### Microcontrolador
Es como el «cerebro» del sistema y se compone de:

* Procesador.
* Memoria.
* Entradas y salidas.
* Programa almacenado.

### Sensores
Permiten que el sistema **perciba** algo.

* Temperatura.
* Luz.
* Distancia.
* Movimiento.
* Humedad.

### Actuadores
Permiten que el sistema **actúe sobre el mundo físico**.

* Motor.
* LED.
* Relé.
* Buzzer.
* Servomotor.

### Esquema de interacción

```mermaid
flowchart TD
    MF1[MUNDO FÍSICO] --> S[SENSOR]
    S --> M[MICROCONTROLADOR]
    M --> A[ACTUADOR]
    A --> MF2[MUNDO FÍSICO]
```

> *Los sensores permiten medir. Los actuadores permiten actuar. El programa decide qué hacer con la información.*

---

## Actividad 1: Diseñá un sistema embebido

Armar grupos de 3 o 4 alumnos. Cada grupo debe elegir uno de estos problemas:

### Opción A: Invernadero automático
El sistema debe controlar las condiciones de un invernadero.

**Preguntas:**
* ¿Qué necesita medir?
* ¿Qué sensores usaría?
* ¿Qué decisiones debería tomar?
* ¿Qué actuadores utilizaría?

### Opción B: Sistema de alarma
Debe detectar si alguien ingresa a un lugar.

**Preguntas:**
* ¿Qué información recibe?
* ¿Qué sensor podría utilizar?
* ¿Qué sucede cuando detecta movimiento?
* ¿Cómo avisa?

### Opción C: Semáforo inteligente
Debe controlar el tránsito.

**Preguntas:**
* ¿Cuáles son las entradas?
* ¿Cuáles son las salidas?
* ¿Qué decisiones debe tomar?
* ¿Cómo podría detectar que hay muchos autos?

### Opción D: Riego automático
Debe regar una planta cuando la tierra está seca.

El grupo debe completar:

| Elemento | Respuesta |
| :--- | :--- |
| **Problema** | ¿Qué queremos resolver? |
| **Entrada** | ¿Qué información recibe? |
| **Sensor** | ¿Qué utiliza para medir? |
| **Procesamiento** | ¿Qué decisión toma? |
| **Salida** | ¿Qué acción realiza? |
| **Actuador** | ¿Qué elemento actúa? |

---

## Desafío: Diseñá un sistema embebido para resolver un problema cotidiano

Pensá en algún **problema o situación de tu vida cotidiana** que podría resolverse o mejorarse utilizando tecnología.

Diseñá un **sistema embebido** que pueda ayudar a resolver ese problema:

1. ¿Qué problema querés resolver?
2. ¿Cómo funcionaría tu sistema?
3. ¿Qué información debería recibir? *(Entradas o sensores)*
4. ¿Qué procesaría o decidiría el microcontrolador?
5. ¿Qué acción realizaría? *(Salida o actuador)*
6. Realizá un esquema simple utilizando el modelo:

```mermaid
flowchart LR
    E[ENTRADA] --> P[PROCESAMIENTO] --> S[SALIDA]
```

Finalmente, agregá un **dibujo o diagrama** de cómo imaginás tu sistema.
