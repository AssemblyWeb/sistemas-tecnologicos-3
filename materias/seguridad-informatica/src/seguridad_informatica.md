# Seguridad informática

## ¿Qué es un ataque informático?

Un ataque informático es cualquier acción deliberada donde un tercero intenta ingresar, romper, alterar o dejar fuera de servicio un sistema, una red o un dispositivo sin autorización.

### Los 3 objetivos de un ataque (la tríada CID)

En seguridad informática, decimos que un ataque siempre busca romper al menos uno de estos tres pilares:

* **Confidencialidad (ver lo que no deben):** cuando alguien accede a información privada.
  * *Ejemplo:* te roban la contraseña de Instagram, leen tus chats o filtran la base de datos con las notas de la escuela.
* **Integridad (cambiar lo que no deben):** cuando alteran la información para que deje de ser real o confiable.
  * *Ejemplo:* un atacante entra al *homebanking* de un usuario y cambia el número de cuenta de destino de una transferencia, o modifica un archivo de configuración para desactivar el antivirus.
* **Disponibilidad (dejar fuera de servicio un sistema):** cuando bloquean el acceso a un servicio para que nadie pueda usarlo.
  * *Ejemplo:* tumbar la página web del gobierno o de la escuela un día clave, o infectar una computadora con un virus que te encripta el disco rígido y no te deja arrancar el sistema operativo.

### ¿Quiénes hacen esto y por qué?

Olvídense de la película del pibe con capucha negra en un sótano oscuro tipeando a toda velocidad. Hoy la realidad es más variada:

1. **Por plata:** la mayoría de los ataques buscan extorsionar (pedir un rescate para devolver los datos) o robar credenciales para sacar plata de cuentas bancarias y billeteras virtuales.
2. **Sistemas automáticos (*bots*):** no hay un humano buscando tu computadora específica; hay programas dando vueltas por internet escaneando miles de direcciones IP por segundo a ver cuál tiene un puerto abierto o una contraseña débil tipo `123456`.
3. **Curiosidad o *script kiddies*:** gente que descarga herramientas ya hechas en internet y las prueba contra redes abiertas o servidores para ver qué pasa, sin medir las consecuencias.

---

## Ingeniería social

La ingeniería social no es romper un sistema informático a puro código ni escribir un *script* complejo en la consola. Es algo más viejo que la informática misma: **hackear a las personas**.

### ¿Cómo funciona el engaño?

Los ciberdelincuentes no buscan una falla en el software; buscan una falla en cómo pensamos. Usan la psicología para jugar con cuatro cosas básicas: **la urgencia, el miedo, la curiosidad o el interés por conseguir algo gratis**. Cuando actuamos por impulso o bajo presión, dejamos de pensar con lógica y no verificamos lo que estamos haciendo.

* ***Phishing* (el anzuelo por correo o mensaje):** te llega un correo o mensaje que dice: *«Tu cuenta de Instagram o Mercado Pago va a ser bloqueada en 2 horas por actividad sospechosa. Entrá a este enlace para verificar tu identidad»*. Te entra el pánico por la urgencia, tocás el enlace, entrás a una página que es idéntica a la real, ponés tu usuario y clave... y se los regalaste en bandeja.
* ***Smishing*:** el mismo engaño realizado mediante mensajes de texto (SMS).
* ***Vishing*:** el engaño realizado mediante llamadas telefónicas.

---

## Malware

El término *malware* viene de la unión de dos palabras en inglés: *malicious ware* (software malicioso). Básicamente, es cualquier programa, *script* o código diseñado intencionalmente para infectar, alterar, robar datos o tomar el control de un dispositivo sin el permiso del dueño.

1. **Virus:** es un código que necesita un «archivo huésped» para funcionar (un ejecutable `.exe`, un archivo de Word o un PDF). Cuando ejecutás ese archivo, el virus se activa y busca infectar otros programas de la compu.
2. **Gusano (*worm*):** a diferencia del virus, el gusano no necesita infectar un archivo ni que un humano le dé doble clic. Se aprovecha de fallas de red para saltar de una compu a otra automáticamente por la red del colegio o de tu casa.
3. **Troyano (*trojan*):** es el clásico «regalo envenenado». Te descargás un programa que parece genial (un *mod* de juego, un instalador pirata de Photoshop, un ejecutable para activar Windows gratis), pero por dentro trae una «puerta trasera» (*backdoor*) que le da control total de tu sistema a un atacante externo.
4. ***Ransomware* (el secuestrador):** hoy en día es la amenaza más peligrosa a nivel comercial e industrial. Apenas entra a tu equipo, encripta (cifra) todos tus archivos personales (fotos, proyectos, documentos) y te muestra una pantalla exigiendo un pago en criptomonedas para darte la clave de desencriptación.
5. ***Spyware* y *keyloggers* (los espías):** programas invisibles que corren en segundo plano. Un *keylogger*, por ejemplo, registra absolutamente cada tecla que tocás en el teclado y se la envía al atacante (ideal para robar contraseñas mientras las tipeás).
6. ***Botnets* (compus zombi):** infectan tu equipo no para romperlo, sino para usar el procesador y la placa de red junto a miles de otras compus infectadas en el mundo para lanzar ataques masivos a páginas web sin que te des cuenta.

---

## Contraseñas seguras

Una contraseña no está para frenar a un humano adivinando letras frente a la pantalla; está pensada para resistir contra procesadores informáticos procesando millones de combinaciones por segundo.

### ¿Cómo rompe un atacante una contraseña?

Para diseñar una clave fuerte, primero hay que entender cómo las descubren los programas automatizados:

1. **Ataques de diccionario:** un *script* descarga listas de millones de palabras comunes, nombres, países, clubes de fútbol y combinaciones típicas (`123456`, `contraseña`, `river2025`, `qwerty`). Si tu clave está en un diccionario, cae en menos de un segundo.
2. **Ataques de fuerza bruta:** el software prueba todas las combinaciones posibles de caracteres (letras, números, símbolos) una por una hasta dar con la correcta.
3. **Reutilización de credenciales (*credential stuffing*):** si usás la misma contraseña para el correo de la escuela, la cuenta de Discord, el juego en línea y Mercado Pago... en el momento en que vulneran la base de datos de una página chica donde te registraste hace tres años, esa clave filtrada la prueban automáticamente en todos los servicios grandes.

### La paradoja de la complejidad: longitud vs. símbolos

Mucha gente cree que una contraseña como `P@ssw0rd1!` es supersegura porque tiene mayúsculas, números y símbolos. La realidad es que los algoritmos de *cracking* ya tienen programadas esas sustituciones obvias (cambiar la `a` por `@` o la `o` por `0`).

Lo que realmente destruye la capacidad de cálculo de una computadora es la **entropía**, que depende directamente de la **longitud** de la clave:

* **Clave corta y compleja (`K#9x!m`):** tiene pocos caracteres. Un software de fuerza bruta la saca en milisegundos porque la cantidad total de combinaciones es baja.
* **Frase de paso (*passphrase*, ej. `MateCalienteTermoCelular42`):** es larga (más de 20 caracteres), no usa sustituciones raras y es facilísima de recordar para un humano, pero para una computadora representa un número astronómico de combinaciones que tardaría siglos en probar.

### Los 4 pilares de una contraseña segura

1. **Longitud mínima de 12 a 16 caracteres:** usar frases de paso compuestas por 3 o 4 palabras no relacionadas.
2. **Unicidad:** una contraseña distinta para cada cuenta. Jamás repetir claves entre servicios importantes.
3. **Uso de gestores de contraseñas (*password managers*):** nadie puede memorizar 40 contraseñas de 16 caracteres aleatorios. Herramientas como Bitwarden, KeePass o el gestor integrado del sistema operativo guardan todo cifrado en una «bóveda» y solo tenés que acordarte de una única clave maestra.
4. **Verificación en dos pasos (2FA / MFA):** es el chaleco antibalas. Añade una segunda capa de seguridad: *algo que sabés* (la contraseña) + *algo que tenés* (un código temporal generado por una aplicación como Google Authenticator o Aegis en tu celular). Incluso si te roban la clave, no pueden entrar sin tu dispositivo.

---

## Actualizaciones

Las actualizaciones son modificaciones que realizan los desarrolladores de un sistema operativo, una aplicación o un dispositivo para mejorar su funcionamiento, corregir errores y solucionar vulnerabilidades de seguridad.

### ¿Por qué son importantes?

Muchos ataques informáticos aprovechan fallas conocidas en programas desactualizados. Cuando una empresa descubre una vulnerabilidad, publica una actualización que la corrige. Si el usuario no la instala, su dispositivo sigue siendo vulnerable.

---

## Copias de seguridad

> *«Existen dos tipos de personas: las que hacen copias de seguridad y las que las van a empezar a hacer después de perderlo todo».*

Una copia de seguridad es un duplicado exacto de tus archivos o de un sistema completo, resguardado en un medio de almacenamiento independiente, para que puedas restaurar la información en caso de un desastre.

### Los 4 enemigos de tus datos

¿Por qué es indispensable tener un plan de copias de seguridad automáticas (*backups*) en una empresa o en la red de la escuela?

1. **Fallas físicas (*hardware*):** los discos rígidos mecánicos (HDD) se desgastan y fallan; las memorias sólidas (SSD) o los pendrives pueden quemarse de un segundo a otro sin dar síntomas previos.
2. **Ataques de *ransomware*:** como vimos al hablar de *malware*, si un *ransomware* te encripta el disco, la única forma real de no pagar un rescate y recuperar todo en pocas horas es restaurando una copia limpia.
3. **Errores humanos:** borrar accidentalmente una base de datos o sobrescribir un proyecto importante con un comando equivocado (mandar a la papelera lo que no debías o ejecutar un `rm -rf` desafortunado).
4. **Accidentes o robos:** un corte de luz que daña el equipo, un incendio en el edificio o el robo físico de la computadora o servidor.

---

## Wi-Fi

En una red Wi-Fi pública o abierta (de una plaza, un colectivo o un café), el tráfico viaja por el aire sin cifrar a nivel de red. Cualquiera conectado a esa misma antena puede interceptar los paquetes de datos que entran y salen de tu celular.

### Los 2 riesgos principales

1. ***Man-in-the-middle* (el intermediario):** un atacante usa programas para «ponerse en el medio» de tu celular y el *router*. Todo lo que enviás o recibís pasa primero por su compu.
2. ***Evil twin* (el gemelo falso):** alguien prende un *router* propio con el mismo nombre del lugar (ejemplo: `WIFI_GRATIS_PLAZA`). Tu teléfono se conecta automáticamente pensando que es la red real, pero le estás entregando tus datos directamente al atacante.

### Las 3 reglas de supervivencia

* **Cero cuentas sensibles:** jamás abran Mercado Pago, *homebanking* ni redes sociales en una red Wi-Fi abierta. Para eso usen siempre sus datos móviles (4G/5G).
* **Activen una VPN:** si están obligados a usar Wi-Fi pública, la VPN crea un «túnel cifrado» para que nadie pueda espiar lo que navegan.
* **Apaguen el Wi-Fi automático:** desactiven la opción «Conectarse automáticamente a redes abiertas» para evitar que el celular se enganche solo a antenas sospechosas.