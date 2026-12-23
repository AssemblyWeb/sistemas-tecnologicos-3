# Fundamentos y selección de resistencias 

## 1. ¿Qué es una resistencia?

Una resistencia (o *resistor*) es un componente electrónico básico y pasivo cuya función principal es oponerse al paso de la corriente eléctrica dentro de un circuito. Al dificultar el paso de los electrones, la resistencia nos permite controlar cuánta corriente fluye por un camino específico y ajustar los niveles de tensión (voltaje) en diferentes puntos del circuito.

**Analogía hidráulica:** Imagina un caño por el que circula agua. La corriente eléctrica ($I$) es el caudal de agua, la tensión ($V$) es la presión que empuja el agua, y la resistencia ($R$) es una angostura o estrangulamiento en el caño. Si achicas el paso del caño, pasa menos caudal de agua. De la misma forma, a mayor resistencia eléctrica, menor corriente fluye.

![Diagrama de la analogía hidráulica](analogia_hidraulica.svg)

La relación fundamental entre estas tres magnitudes está dada por la **ley de Ohm**:

$$V = I \times R \quad \Big| \quad I = \frac{V}{R} \quad \Big| \quad R = \frac{V}{I}$$

* **$V$ (tensión o voltaje):** se mide en voltios ($\text{V}$).
* **$I$ (corriente o intensidad):** se mide en amperios ($\text{A}$) o miliamperios ($\text{mA}$).
* **$R$ (resistencia):** se mide en ohmios ($\Omega$).

Además, cuando los electrones chocan al pasar por la resistencia, generan calor. Esa energía eléctrica perdida en forma de calor se conoce como **disipación de potencia ($P$)**:

$$P = V \times I = I^2 \times R \quad \text{(se mide en vatios o watts, W)}$$

---

## 2. Código de colores: ¿cómo saber el valor de una resistencia?

Dado que las resistencias de carbón comerciales son muy pequeñas para imprimirles números leíbles a simple vista, se utiliza un sistema de **bandas de colores** pintadas sobre su cuerpo para indicar su valor en ohmios ($\Omega$) y su tolerancia.

### Tabla universal del código de colores

<table>
  <thead>
    <tr>
      <th style="text-align:left; padding:8px; border:1px solid #cbd5e1;">Color</th>
      <th style="text-align:center; padding:8px; border:1px solid #cbd5e1;">1.ª banda (1.er dígito)</th>
      <th style="text-align:center; padding:8px; border:1px solid #cbd5e1;">2.ª banda (2.º dígito)</th>
      <th style="text-align:center; padding:8px; border:1px solid #cbd5e1;">3.ª banda (multiplicador)</th>
      <th style="text-align:center; padding:8px; border:1px solid #cbd5e1;">4.ª banda (tolerancia)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="background-color:#000000; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Negro</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">0</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">0</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 1 \ (10^0)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
    </tr>
    <tr>
      <td style="background-color:#6f4e37; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Marrón</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">1</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">1</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 10 \ (10^1)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 1\%$</td>
    </tr>
    <tr>
      <td style="background-color:#dc2626; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Rojo</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">2</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">2</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 100 \ (10^2)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 2\%$</td>
    </tr>
    <tr>
      <td style="background-color:#f97316; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Naranja</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">3</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">3</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 1000 / 1\text{ k} \ (10^3)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
    </tr>
    <tr>
      <td style="background-color:#eab308; color:#0f172a; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Amarillo</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">4</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">4</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 10\,000 / 10\text{ k} \ (10^4)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
    </tr>
    <tr>
      <td style="background-color:#16a34a; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Verde</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">5</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">5</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 100\,000 / 100\text{ k} \ (10^5)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 0,5\%$</td>
    </tr>
    <tr>
      <td style="background-color:#2563eb; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Azul</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">6</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">6</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 1\,000\,000 / 1\text{ M} \ (10^6)$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 0,25\%$</td>
    </tr>
    <tr>
      <td style="background-color:#7c3aed; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Violeta</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">7</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">7</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 0,1\%$</td>
    </tr>
    <tr>
      <td style="background-color:#64748b; color:#ffffff; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Gris</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">8</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">8</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
    </tr>
    <tr>
      <td style="background-color:#ffffff; color:#0f172a; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Blanco</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">9</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">9</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
    </tr>
    <tr>
      <td style="background-color:#d4af37; color:#0f172a; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Dorado</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 0,1$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 5\%$</td>
    </tr>
    <tr>
      <td style="background-color:#cbd5e1; color:#0f172a; font-weight:bold; padding:8px; border:1px solid #cbd5e1;">Plateado</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">-</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\times 0,01$</td>
      <td style="text-align:center; padding:8px; border:1px solid #cbd5e1;">$\pm 10\%$</td>
    </tr>
  </tbody>
</table>

### ¿Cómo se lee una resistencia de 4 bandas?

1. Colocá la resistencia de manera que la banda dorada o plateada quede a la derecha.
2. Leé la **1.ª y 2.ª banda** de izquierda a derecha: forman un número de dos dígitos.
3. Multiplicá ese número por el valor indicado en la **3.ª banda (multiplicador)**.
4. La **4.ª banda** indica qué tan precisa es la fabricación **(tolerancia)**.

---

## 3. ¿Cómo elegir las resistencias según su función en nodos embebidos?

En el diseño de nodos de control y microcontroladores (como Arduino, ESP32, STM32 o Raspberry Pi Pico), no elegimos valores al azar. Los colores y valores de las resistencias se eligen según la **tarea específica** que desempeñan:

### 3.1. Protección de leds (limitadoras de corriente)

* **Función:** evitar que un pin GPIO del microcontrolador o el propio led se quemen por exceso de corriente. Un led común requiere unos $10\text{ mA}$ a $15\text{ mA}$ ($0,010\text{ A} - 0,015\text{ A}$) y consume aproximadamente $2\text{ V}$.
* **Cálculo básico (para pin de $5\text{ V}$):**
  $$R = \frac{V_{\text{pin}} - V_{\text{LED}}}{I_{\text{LED}}} = \frac{5\text{ V} - 2\text{ V}}{0,015\text{ A}} = \frac{3\text{ V}}{0,015\text{ A}} = 200\ \Omega$$
  $\rightarrow$ **Se elige el valor comercial más cercano: $220\ \Omega$.**
* **Colores de la resistencia de $220\ \Omega$ ($5\%$):**
  * **Rojo ($2$) + rojo ($2$) + marrón ($\times 10$) + dorado ($\pm 5\%$)**
  * *Código visual:* rojo - rojo - marrón - dorado.
* **Si usamos un microcontrolador de $3,3\text{ V}$ (ej. ESP32):**
  $$R = \frac{3,3\text{ V} - 2\text{ V}}{0,010\text{ A}} = 130\ \Omega$$
  $\rightarrow$ Se usa comúnmente **$220\ \Omega$ o $330\ \Omega$** (naranja - naranja - marrón - dorado).

### 3.2. Fijación de estado lógico (resistencias *pull-up* y *pull-down*)

* **Función:** evitar «lecturas flotantes» en los pines de entrada digital cuando un pulsador o sensor electromecánico no está presionado. Garantizan un «1» lógico ($3,3\text{ V} / 5\text{ V}$) o un «0» lógico ($\text{GND}$).
* **Criterio de elección:** necesitamos limitar la corriente para no crear un cortocircuito cuando se presiona el botón, pero sin que el valor sea tan alto como para generar retardos de señal. El valor estándar universal es **$10\text{ k}\Omega$ ($10\,000\ \Omega$)**.
* **Colores de la resistencia de $10\text{ k}\Omega$ ($5\%$):**
  * **Marrón ($1$) + negro ($0$) + naranja ($\times 1000$) + dorado ($\pm 5\%$)**
  * *Código visual:* marrón - negro - naranja - dorado.

### 3.3. Adaptación de tensión para sensores (divisor de tensión)

* **Función:** reducir el voltaje de un sensor comercial o batería de alta tensión (ej. $12\text{ V}$) para que pueda medirse de forma segura en la entrada analógica ($\text{ADC}$) del microcontrolador (máximo $3,3\text{ V}$ o $5\text{ V}$).
* **Fórmula:**
  $$V_{\text{salida}} = V_{\text{entrada}} \times \left[ \frac{R_2}{R_1 + R_2} \right]$$
* **Ejemplo práctico:** adaptar una batería de $12\text{ V}$ para un pin analógico de $3,3\text{ V}$.
  * Elegimos $R_1 = 30\text{ k}\Omega$ y $R_2 = 10\text{ k}\Omega$.
  * $$V_{\text{salida}} = 12\text{ V} \times \left[ \frac{10\text{ k}\Omega}{30\text{ k}\Omega + 10\text{ k}\Omega} \right] = 12\text{ V} \times \frac{1}{4} = 3\text{ V} \quad (\text{rango seguro de } 0 \text{ a } 3,3\text{ V})$$
* **Colores requeridos:**
  * Para $10\text{ k}\Omega$: marrón - negro - naranja - dorado.
  * Para $30\text{ k}\Omega$ (o $33\text{ k}\Omega$ comercial): naranja - naranja - naranja - dorado.

---

## 4. Resumen de colores para el taller técnico

| Valor | Código de colores (4 bandas) | Uso principal en microcontroladores |
| :--- | :--- | :--- |
| **$220\ \Omega$** | Rojo - rojo - marrón - dorado | Protección de ledes en pines de $5\text{ V}$ |
| **$330\ \Omega$** | Naranja - naranja - marrón - dorado | Protección de ledes en pines de $3,3\text{ V}$ / optoacopladores |
| **$1\text{ k}\Omega$** | Marrón - negro - rojo - dorado | Excitación de base en transistores BJT (ej. 2N2222) |
| **$10\text{ k}\Omega$** | Marrón - negro - naranja - dorado | Resistencias *pull-up* / *pull-down* para pulsadores y sensores digitales |
| **$100\text{ k}\Omega$** | Marrón - negro - amarillo - dorado | Reducción extrema de consumo en nodos a batería / filtrados RC |