# Subnetting paso a paso: para qué sirve y cómo se hace (FLSM y VLSM)


## 1. Palabras clave (glosario)

- **Red**: un grupo de dispositivos conectados entre sí (ordenadores, móviles, impresoras…).
- **Host**: cualquier dispositivo que tiene una dirección IP. Un ordenador es un host. Una impresora de red también.
- **Dirección IP**: el "número de casa" de un dispositivo en la red. Ejemplo: `192.168.10.25`.
- **Máscara de subred**: un número que nos dice **qué parte de la IP es la calle (la red)** y **qué parte es el número de la casa (el host)**. Ejemplo: `255.255.255.0`.
- **Prefijo (/24, /26…)**: otra forma de escribir la máscara. El número dice **cuántos bits son de red**. `/24` es lo mismo que `255.255.255.0`.
- **Bit**: un 0 o un 1. Una IP tiene **32 bits** en total.
- **Dirección de red**: la primera dirección de una red. Es el "nombre" de la red. **No se puede poner a un dispositivo.**
- **Dirección de broadcast**: la última dirección de una red. Sirve para hablar con todos a la vez. **No se puede poner a un dispositivo.**
- **Rango de hosts utilizables**: las direcciones que sí podemos poner a dispositivos. Van desde la siguiente a la de red hasta la anterior a la de broadcast.
- **Subred**: una de las redes pequeñas que salen al dividir una red grande.
- **FLSM**: *Fixed Length Subnet Mask*. Todas las subredes tienen **el mismo tamaño**.
- **VLSM**: *Variable Length Subnet Mask*. Las subredes tienen **tamaños distintos**.

---

## 2. ¿Para qué sirve el subnetting?

### 2.1. Un ejemplo con un instituto

Imagina un instituto con **300 ordenadores**. Todos están conectados en **una sola red enorme**. Es como si todo el instituto fuera **una sola aula gigante** sin paredes.

En esa aula gigante pasa esto:

- Todo el mundo oye a todo el mundo. Hay **mucho ruido**.
- Cualquier alumno podría entrar en el ordenador de Secretaría. **No hay seguridad.**
- Si algo falla, es muy difícil saber **dónde** falla.

La solución es **poner paredes**: aula de Informática, aula de Idiomas, Profesorado, Secretaría. Cada una es una **subred**.

### 2.2. Para qué sirve (resumen)

1. **Menos ruido.** En una red hay mensajes que llegan a todos (broadcast). Si la red es enorme, hay demasiados y la red va lenta. Con redes pequeñas, el ruido se queda dentro de cada una.
2. **Más seguridad.** Podemos decidir quién puede hablar con quién. Por ejemplo: los alumnos **no** pueden entrar en la red de Secretaría.
3. **Más orden.** Cada departamento tiene su red. Si algo falla, sabemos dónde mirar.
4. **No malgastar direcciones.** Las direcciones IP son limitadas. Con subnetting damos a cada red **solo las que necesita**.

### 2.3. Idea para recordar

> Subnetting = **dividir** una red grande en trozos más pequeños para tener **orden, seguridad, rapidez y ahorro**.

---

## 3. Lo que necesitas saber antes de empezar

### 3.1. Una IP tiene dos partes

Tomamos la IP `192.168.10.0/24`.

- El `/24` significa: **los primeros 24 bits son de RED**.
- Como la IP tiene 32 bits, quedan **8 bits para HOST** (32 − 24 = 8).

Piensa en una dirección postal:

- La **calle** es la parte de red (es igual para todos los vecinos).
- El **número de la casa** es la parte de host (es distinto en cada casa).

**Cuantos más bits de host, más casas caben en la calle.**

### 3.2. Las potencias de 2 (apréndetelas)

En redes todo funciona con potencias de 2. Sirven para saber **cuántas direcciones caben**.

- 2^1 = 2
- 2^2 = 4
- 2^3 = 8
- 2^4 = 16
- 2^5 = 32
- 2^6 = 64
- 2^7 = 128
- 2^8 = 256

Truco: **cada vez que añades un bit, el número se duplica.**

### 3.3. ¿Cuántos hosts caben? La fórmula

**Hosts utilizables = 2^h − 2**

(La *h* es el número de **bits de host**.)

**¿Por qué restamos 2?** Porque de todas las direcciones de una red hay **2 que no podemos usar**:

1. La **primera** (dirección de red).
2. La **última** (dirección de broadcast).

Ejemplo: con 8 bits de host → 2^8 = 256 direcciones. Quitamos 2 → **254 hosts utilizables**.

### 3.4. Tabla que debes tener a mano

Esta tabla te ahorra muchos cálculos. Puedes usarla en clase y en los exámenes si tu profesor/a lo permite.

- **/24** → máscara 255.255.255.0 → bits de host: 8 → direcciones: 256 → **hosts: 254**
- **/25** → máscara 255.255.255.128 → bits de host: 7 → direcciones: 128 → **hosts: 126**
- **/26** → máscara 255.255.255.192 → bits de host: 6 → direcciones: 64 → **hosts: 62**
- **/27** → máscara 255.255.255.224 → bits de host: 5 → direcciones: 32 → **hosts: 30**
- **/28** → máscara 255.255.255.240 → bits de host: 4 → direcciones: 16 → **hosts: 14**
- **/29** → máscara 255.255.255.248 → bits de host: 3 → direcciones: 8 → **hosts: 6**
- **/30** → máscara 255.255.255.252 → bits de host: 2 → direcciones: 4 → **hosts: 2**

Fíjate: **al subir 1 en el prefijo, el tamaño se reduce a la mitad.**

### 3.5. El "salto" o tamaño del bloque

El **salto** es el número de direcciones que tiene cada subred. Es la columna **"direcciones"** de la tabla de arriba.

El salto nos dice **dónde empieza la siguiente subred**. Lo veremos en los ejemplos.

**Fórmula para calcular el salto automáticamente:** si la red original tiene **H bits de host** y necesitas **S subredes**:

1. Calcula los bits que se toman prestados: busca el menor número **n** para el que **2^n ≥ S**.
2. Calcula los bits de host que quedan: **h = H − n**.
3. El salto es **2^h direcciones**.

**Ejemplo:** una red **/24** tiene H = 8 bits de host. Para 4 subredes, **2² = 4**, así que **n = 2**; quedan 6 bits de host y el salto es **2⁶ = 64 direcciones**.


---

## 4. FLSM: todas las subredes del mismo tamaño

### 4.1. La idea

Imagina una **tableta de chocolate** que cortas en **trozos iguales**. Todos los trozos tienen el mismo tamaño. Eso es FLSM.

**Ventaja:** es fácil y ordenado. **Inconveniente:** si una subred necesita pocos equipos, se desperdician direcciones.

### 4.2. Estrategia paso a paso

Te damos una red y te piden **un número de subredes**. Sigue estos pasos **en este orden**.

**Paso 1. Anota los datos.** Escribe: la red, el prefijo y cuántas subredes te piden.

**Paso 2. Calcula cuántos bits vas a "pedir prestados" a la parte de host.** Busca el **menor número *n*** tal que **2^n ≥ subredes que necesitas**.

- Si necesitas 4 subredes → 2^2 = 4 → *n* = 2.
- Si necesitas 5 subredes → 2^2 = 4 (no llega), 2^3 = 8 (sí llega) → *n* = 3.

**Paso 3. Calcula el nuevo prefijo.** **Nuevo prefijo = prefijo antiguo + n.**

**Paso 4. Calcula el salto.** Mira la tabla del apartado 3.4 con el nuevo prefijo. El salto es el número de direcciones de cada subred.

**Paso 5. Escribe la lista de subredes.**

- La primera empieza en la dirección de red original.
- Cada subred siguiente empieza **sumando el salto**.

**Paso 6. Para cada subred, rellena su ficha.**

- **Dirección de red**: donde empieza.
- **Primer host**: dirección de red + 1.
- **Broadcast**: la dirección **anterior** a donde empieza la siguiente subred.
- **Último host**: broadcast − 1.

**Paso 7. Comprueba.**

- ¿Tengo todas las subredes que pedían (o más)?
- ¿La última subred termina en el final de la red original?
- ¿Todas tienen el mismo tamaño?

### 4.3. Ejemplo resuelto 1

**Enunciado:** tenemos la red `192.168.10.0/24`. Necesitamos **4 subredes** del mismo tamaño.

**Paso 1. Datos.** Red: 192.168.10.0. Prefijo: /24. Subredes: 4.

**Paso 2. Bits prestados.** 2^2 = 4. Entonces **n = 2**.

**Paso 3. Nuevo prefijo.** 24 + 2 = **/26**. La máscara es **255.255.255.192**.

**Paso 4. Salto.** Con /26 hay 6 bits de host: 2^6 = **64**. Cada subred tiene 64 direcciones y **62 hosts utilizables**.

**Paso 5. Subredes.** Empiezan en 0 y sumamos 64 cada vez: **0, 64, 128, 192**.

**Paso 6. Fichas.**

- **Subred 1**: red 192.168.10.**0**/26 → hosts del .1 al .62 → broadcast .63
- **Subred 2**: red 192.168.10.**64**/26 → hosts del .65 al .126 → broadcast .127
- **Subred 3**: red 192.168.10.**128**/26 → hosts del .129 al .190 → broadcast .191
- **Subred 4**: red 192.168.10.**192**/26 → hosts del .193 al .254 → broadcast .255

**Paso 7. Comprobación.**

- Hay 4 subredes. ✔
- La última termina en .255, que es el final de la red original. ✔
- Todas tienen 64 direcciones. ✔

### 4.4. Ejemplo resuelto 2 (cuando el número no es exacto)

**Enunciado:** red `192.168.1.0/24`. Necesitamos **6 subredes**.

- **Paso 2.** 2^2 = 4 (no llega). 2^3 = 8 (sí llega). **n = 3.**
- **Paso 3.** 24 + 3 = **/27** (máscara 255.255.255.224).
- **Paso 4.** Salto = 32. Hosts utilizables = 30.
- **Paso 5.** Salen **8 subredes**, aunque solo necesitamos 6: 0, 32, 64, 96, 128, 160, 192, 224.

Usamos las 6 primeras. Las **2 últimas quedan libres** para el futuro.

### 4.5. Errores típicos en FLSM

- ❌ Olvidar restar 2 a los hosts. ✔ Hosts = direcciones − 2.
- ❌ Sumar mal el salto. ✔ Escribe la lista de inicios: 0, 64, 128, 192.
- ❌ Poner al primer equipo la dirección de red. ✔ El primer host es **red + 1**.
- ❌ Confundir el prefijo antiguo con el nuevo. ✔ Nuevo = antiguo + n.

---

## 5. El problema de FLSM (y por qué existe VLSM)

Imagina una empresa con estas redes:

- Oficina grande: **100** equipos.
- Oficina mediana: **50** equipos.
- Oficina pequeña: **20** equipos.
- Enlace entre dos routers: **2** equipos.

Con FLSM, **todas las subredes tienen que ser iguales**. Para que quepan los 100 equipos, necesitamos /25 (126 hosts). Entonces:

- 4 subredes /25 = 4 × 128 = **512 direcciones**.
- Pero nuestra red /24 solo tiene **256**.

**¡No cabe!** Además, el enlace de 2 equipos ocuparía 128 direcciones. Es un gran desperdicio.

La solución es **VLSM**: dar a cada red **solo el tamaño que necesita**.

---

## 6. VLSM: subredes de distinto tamaño

### 6.1. La idea

Imagina que repartes **tarta** en una fiesta. A unos invitados les das un trozo grande y a otros uno pequeño, según el hambre que tengan. No cortas todos los trozos iguales.

### 6.2. La regla de oro

> **Siempre empieza por la subred MÁS GRANDE y termina por la MÁS PEQUEÑA.**

¿Por qué? Porque si empiezas por las pequeñas, los huecos que quedan pueden no servir para las grandes. Es como guardar en una maleta: primero lo grande, luego lo pequeño.

### 6.3. Estrategia paso a paso

**Paso 1. Anota los datos.** Red de partida, prefijo y cuántos equipos necesita cada subred.

**Paso 2. Ordena de MAYOR a MENOR** según el número de equipos.

**Paso 3. Para cada subred, calcula su tamaño.** Busca el menor número de bits de host *h* tal que **2^h − 2 ≥ equipos**.

- Usa la tabla del apartado 3.4. Busca la fila con hosts suficientes y **elige la más pequeña que cumpla**.
- El prefijo es **32 − h**.
- El salto es **2^h**.

**Paso 4. Asigna la primera subred.** Empieza en la dirección de red original.

**Paso 5. Asigna la siguiente.** La siguiente subred empieza en **el broadcast anterior + 1** (o lo que es lo mismo: **inicio anterior + salto anterior**).

**Paso 6. Repite el paso 5** hasta terminar con todas las subredes.

**Paso 7. Rellena la ficha de cada subred**: red, máscara, primer host, último host, broadcast.

**Paso 8. Comprueba.**

- ¿Hay alguna subred que se solape con otra? (No debe.)
- ¿Todo cabe dentro de la red original?
- ¿Cada subred tiene hosts suficientes?
- ¿Cuántas direcciones quedan libres?

### 6.4. Ejemplo resuelto

**Enunciado:** red `192.168.10.0/24`. Necesitamos:

- LAN A: **100** equipos
- LAN B: **50** equipos
- LAN C: **20** equipos
- Enlace entre routers: **2** equipos

**Paso 1 y 2. Ordenamos de mayor a menor.** Ya están ordenadas: 100, 50, 20, 2.

**Paso 3. Calculamos el tamaño de cada una.**

- **LAN A (100):** /26 da 62 (no llega). /25 da 126 (sí). → **/25**, salto **128**.
- **LAN B (50):** /27 da 30 (no llega). /26 da 62 (sí). → **/26**, salto **64**.
- **LAN C (20):** /28 da 14 (no llega). /27 da 30 (sí). → **/27**, salto **32**.
- **Enlace (2):** /30 da 2 (justo). → **/30**, salto **4**.

**Pasos 4, 5 y 6. Asignamos desde el principio, una detrás de otra.**

- **LAN A:** empieza en **.0**. Ocupa 128 direcciones: de .0 a .127.
- **LAN B:** empieza en .127 + 1 = **.128**. Ocupa 64: de .128 a .191.
- **LAN C:** empieza en .191 + 1 = **.192**. Ocupa 32: de .192 a .223.
- **Enlace:** empieza en .223 + 1 = **.224**. Ocupa 4: de .224 a .227.

**Paso 7. Fichas finales.**

- **LAN A:** 192.168.10.**0/25** → máscara 255.255.255.128 → hosts .1 a .126 → broadcast .127
- **LAN B:** 192.168.10.**128/26** → máscara 255.255.255.192 → hosts .129 a .190 → broadcast .191
- **LAN C:** 192.168.10.**192/27** → máscara 255.255.255.224 → hosts .193 a .222 → broadcast .223
- **Enlace:** 192.168.10.**224/30** → máscara 255.255.255.252 → hosts .225 y .226 → broadcast .227

**Paso 8. Comprobación.**

- Ninguna se solapa: cada una empieza justo donde acaba la anterior. ✔
- Todo cabe: la última termina en .227 y la red llega hasta .255. ✔
- Libres: de .228 a .255 (**28 direcciones**) para crecer en el futuro. ✔

**Compara:** con FLSM **no cabía**. Con VLSM **sobra espacio**. Esa es la gran ventaja.

### 6.5. Errores típicos en VLSM

- ❌ Empezar por la subred pequeña. ✔ Siempre de **mayor a menor**.
- ❌ Elegir un tamaño que justo no llega (por ejemplo, 30 hosts para 30 equipos si hace falta algo más). ✔ Recuerda que hay que sumar los 2 que no se usan: comprueba siempre con **2^h − 2**.
- ❌ Empezar la siguiente subred en el mismo número donde acaba la anterior. ✔ Empieza en **broadcast + 1**.
- ❌ Dejar huecos sin querer. ✔ Cada subred empieza **justo después** de la anterior.

---

## 7. Diferencias entre FLSM y VLSM

- **Tamaño de las subredes:** FLSM, todas iguales. VLSM, distintas.
- **Dificultad:** FLSM es más fácil. VLSM requiere más pasos.
- **Direcciones desperdiciadas:** FLSM, muchas. VLSM, pocas.
- **Cuándo se usa:** FLSM si todas las redes necesitan lo mismo. VLSM si cada red necesita algo distinto (lo más habitual en la vida real).
- **Orden de trabajo:** FLSM no importa. VLSM, **de mayor a menor**.

---

## 8. Ejercicios para practicar

Hazlos con los pasos que has aprendido. Las soluciones están en el apartado 9.

### Ejercicio 1 (FLSM)

Red `192.168.5.0/24`. Necesitamos **5 subredes** iguales.

Contesta:

1. ¿Cuántos bits pides prestados?
2. ¿Cuál es el nuevo prefijo y la máscara?
3. ¿Cuál es el salto?
4. ¿Cuántos hosts tiene cada subred?
5. Escribe la dirección de red de las 5 subredes.

### Ejercicio 2 (VLSM)

Red `192.168.20.0/24`. Necesitamos:

- Aula de Informática: **60** equipos
- Profesorado: **25** equipos
- Secretaría: **10** equipos
- Enlace entre routers: **2** equipos

Para cada subred escribe: dirección de red con prefijo, primer host, último host y broadcast.

---

## 9. Soluciones (para comprobar tu trabajo)

### Solución del ejercicio 1

1. 2^2 = 4 (no llega), 2^3 = 8 (sí). **3 bits.**
2. 24 + 3 = **/27**. Máscara **255.255.255.224**.
3. Salto = **32**.
4. Hosts por subred = 32 − 2 = **30**.
5. Redes: 192.168.5.**0**, .**32**, .**64**, .**96**, .**128** (todas con /27). Quedan libres .160, .192 y .224.

### Solución del ejercicio 2

Primero el tamaño de cada una:

- 60 equipos → /26 (62 hosts), salto 64.
- 25 equipos → /27 (30 hosts), salto 32.
- 10 equipos → /28 (14 hosts), salto 16.
- 2 equipos → /30 (2 hosts), salto 4.

Después las asignamos en orden:

- **Informática:** 192.168.20.**0/26** → hosts .1 a .62 → broadcast .63
- **Profesorado:** 192.168.20.**64/27** → hosts .65 a .94 → broadcast .95
- **Secretaría:** 192.168.20.**96/28** → hosts .97 a .110 → broadcast .111
- **Enlace:** 192.168.20.**112/30** → hosts .113 y .114 → broadcast .115

Libres: desde .116 hasta .255.

---

## 10. Chuleta de una página

### Fórmulas

- Hosts utilizables = **2^h − 2** (h = bits de host)
- h = **32 − prefijo**
- Nuevo prefijo (FLSM) = **prefijo antiguo + n**
- Para subredes: **2^n ≥ nº de subredes**

### Pasos de FLSM

1. Anota los datos.
2. Calcula *n* (bits prestados).
3. Calcula el nuevo prefijo.
4. Calcula el salto.
5. Escribe las subredes sumando el salto.
6. Rellena las fichas (red, primer host, último host, broadcast).
7. Comprueba.

### Pasos de VLSM

1. Anota los datos.
2. Ordena de **mayor a menor**.
3. Calcula el prefijo y el salto de cada una.
4. La primera empieza en la dirección de red.
5. La siguiente empieza en **broadcast anterior + 1**.
6. Repite hasta terminar.
7. Rellena las fichas.
8. Comprueba que no se solapan y que todo cabe.

### Recuerda siempre

- Primera dirección = **red** (no se usa).
- Última dirección = **broadcast** (no se usa).
- Cada subred empieza **justo después** de que acabe la anterior.

---



### Ejemplo desarrollado

![Ejemplo](./ejemplo.md)

