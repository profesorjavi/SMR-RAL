# 🎮 ByteFest: monta la red de la LAN party

**Boletín de subnetting FLSM con notación CIDR** · Ciclo de Grado Medio SMR

El instituto organiza la **ByteFest** y tu equipo es el responsable de la red. Cada nivel superado os acerca al día del evento. Si la red falla, no hay torneo.

| Nivel | Misión | Dificultad | Ejercicios | Puntos (XP) |
|:---:|---|:---:|:---:|:---:|
| 0 | Acreditaciones | 🟢 | 10 | 100 |
| 1 | ¿Dónde está cada PC? | 🟢 | 10 | 150 |
| 2 | Reparto de zonas | 🟡 | 10 | 200 |
| 3 | La ByteFest crece | 🟠 | 10 | 250 |
| 4 | Soporte técnico | 🔴 | 10 | 300 |

---

## 📘 Antes de jugar: lo imprescindible

- Una dirección IPv4 tiene **32 bits**, repartidos en 4 octetos.
- **CIDR** es la forma de escribir la máscara con un prefijo: `/26` significa que los 26 primeros bits son de red.
- **FLSM** (*Fixed Length Subnet Mask*) significa dividir una red en subredes **del mismo tamaño**: todas comparten la misma máscara.

| Concepto | Fórmula |
|---|---|
| Bits de host (`h`) | `32 - prefijo` |
| Bits prestados (`n`) | `prefijo nuevo - prefijo original` |
| Número de subredes | `2^n` |
| Hosts utilizables por subred | `2^h - 2` |
| Salto entre subredes | `256 - valor del octeto de la máscara que cambia` |

Valor de cada bit de un octeto:

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

### 🧩 Ejemplo resuelto

Divide `192.168.1.0/24` en **4 subredes**.

1. Para 4 subredes hacen falta `n = 2` bits, porque `2^2 = 4`.
2. El nuevo prefijo es `24 + 2 = /26`, es decir, `255.255.255.192`.
3. Quedan `h = 6` bits de host: `2^6 - 2 = 62` hosts por subred.
4. El salto es `256 - 192 = 64`.

| Subred | Dirección de red | Primer host | Último host | Broadcast |
|:---:|---|---|---|---|
| 1 | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

---

## 🟢 Nivel 0: Acreditaciones

Antes de tocar un cable, demuestra que dominas los bits.

**0.1** Pasa a binario la dirección `192.168.37.200`.

**0.2** Pasa a binario la dirección `10.14.255.1`.

**0.3** Pasa a binario la dirección `172.16.129.64`.

**0.4** Pasa a decimal la dirección `11000000.10101000.00001010.01100100`.

**0.5** Para un prefijo `/26`, indica la máscara decimal, los bits de host y los hosts utilizables.

**0.6** Para un prefijo `/28`, indica la máscara decimal, los bits de host y los hosts utilizables.

**0.7** Para un prefijo `/19`, indica la máscara decimal, los bits de host y los hosts utilizables.

**0.8** Escribe en formato CIDR las máscaras `255.255.255.224`, `255.255.240.0` y `255.255.254.0`.

**0.9** Escribe en binario la máscara de un `/21` y pásala a decimal.

**0.10** ¿Es `255.255.255.160` una máscara válida? Justifícalo en binario.

---

## 🟢 Nivel 1: ¿Dónde está cada PC?

Los participantes ya han enchufado sus equipos. Localízalos.

**1.1** El puesto del despacho ya está configurado con la IP `192.168.1.77/26`. Queremos añadir dos ordenadores a esta misma red. Calcula la dirección de red, el primer host, el último host y la dirección de broadcast. Después, propone una IP válida para cada nuevo ordenador (debe pertenecer al mismo rango de hosts y ser distinta de la IP de red, del broadcast y de `192.168.1.77`).


**1.2** Para el equipo `192.168.10.200/27`, calcula red, primer host, último host y broadcast.

**1.3** Para el equipo `10.0.5.130/25`, calcula red, primer host, último host y broadcast.

**1.4** Para el equipo `192.168.4.45/28`, calcula red, primer host, último host y broadcast.

**1.5** Para el equipo `192.168.100.222/29`, calcula red, primer host, último host y broadcast.

**1.6** Para el equipo `172.16.8.99/26`, calcula red, primer host, último host y broadcast.

**1.7** Sin router, ¿pueden jugar juntos `192.168.20.60/27` y `192.168.20.70/27`? Justifícalo.

**1.8** Sin router, ¿pueden jugar juntos `192.168.20.97/27` y `192.168.20.126/27`? Justifícalo.

**1.9** Sin router, ¿pueden jugar juntos `10.1.1.14/28` y `10.1.1.17/28`? Justifícalo.

**1.10** ¿Cuáles de estas IP pueden asignarse a un PC con prefijo `/27`: `192.168.3.32`, `192.168.3.45`, `192.168.3.63`, `192.168.3.65`?

---

## 🟡 Nivel 2: Reparto de zonas

Toca repartir el pabellón en subredes iguales.

**2.1** Divide `192.168.50.0/24` para 4 zonas.Indica prefijo, máscara, hosts por subred y direcciones de red de las zonas usadas. 
Una empresa puede aplicar esta división a sus departamentos: administración usará, ventas, producción y servidores. Así, el router podrá aplicar reglas comunes de seguridad y políticas diferentes por departamento, como limitar el acceso a Internet de servidores o priorizar el tráfico de ventas.


**2.2** Divide `192.168.60.0/24` para 6 zonas. Indica prefijo, máscara, hosts por subred y direcciones de red de las zonas usadas.

**2.3** Divide `192.168.61.0/24` para 2 zonas. Indica prefijo, máscara, hosts por subred y direcciones de red de las zonas usadas.

**2.4** Divide `192.168.62.0/24` para 12 zonas. Indica prefijo, máscara, hosts por subred y direcciones de red de las zonas usadas.

**2.5** Con `192.168.70.0/24`, cada mesa necesita 12 direcciones utilizables. ¿Qué prefijo usarás y cuántas mesas caben?

**2.6** Con `192.168.80.0/24`, cada aula de juego necesita 28 equipos. ¿Qué prefijo usarás y cuántas aulas caben?

**2.7** Divide `192.168.90.0/24` en subredes `/27`. Calcula red, rango y broadcast de la 5.ª.

**2.8** Divide `192.168.91.0/24` en subredes `/28`. Calcula red, rango y broadcast de la 11.ª.

**2.9** En `192.168.95.0/24` dividida en `/27`, ¿en qué número de subred está `192.168.95.173`?

**2.10** Divide `192.168.99.0/24` en 8 subredes. Entrega la tabla completa: red, primer host, último host y broadcast.

---

## 🟠 Nivel 3: La ByteFest crece

El evento es un éxito y las subredes cruzan de octeto. ¡Atención al salto!

**3.1** Divide `172.16.0.0/16` para 10 sedes. Indica prefijo, hosts por subred y la red de la 10.ª.

**3.2** Divide `10.20.0.0/22` en subredes `/25`. ¿Cuáles son la red y el broadcast de la 6.ª?

**3.3** Divide `172.20.0.0/16` en subredes `/22`. ¿Cuáles son la red y el broadcast de la 13.ª?

**3.4** Divide `10.0.0.0/8` en subredes `/12`. ¿Cuáles son la red y el broadcast de la 7.ª?

**3.5** ¿A qué red pertenece `172.16.100.200/20`? Indica también rango y broadcast.

**3.6** ¿A qué red pertenece `10.45.200.17/19`? Indica también rango y broadcast.

**3.7** ¿A qué red pertenece `192.168.141.9/21`? Indica también rango y broadcast.

**3.8** Con `10.0.0.0/16`, cada sede necesita 500 equipos. ¿Qué prefijo usarás y cuántas sedes caben?

**3.9** ¿Es `10.20.1.255` una IP válida para un equipo en `10.20.0.0/22`? ¿Y al dividirla en `/25`?

**3.10** Si divides `172.31.0.0/16` en subredes `/21`, ¿en qué número de subred está `172.31.77.5`?

---

## 🔴 Nivel 4: Soporte técnico

Empiezan las quejas. Encuentra el fallo y propón una solución. Salvo que se indique otra cosa, las zonas usan las subredes `/26` de `192.168.50.0/24`.

**4.1** Un PC con `192.168.50.70/26` y puerta de enlace `192.168.50.1` no sale a Internet.

**4.2** La impresora de acreditaciones tiene la IP `192.168.50.127/26` y nadie puede imprimir.

**4.3** El servidor de *Minecraft* tiene `192.168.50.128/26` y no acepta esa configuración.

**4.4** Dos amigos con `192.168.50.62/26` y `192.168.50.66/26` no se ven. No hay router.

**4.5** El PC A tiene `192.168.50.10/24` (máscara mal puesta) y el PC B `192.168.50.75/26`. Hay un router entre ambos, sin *proxy ARP*, y no comunican.

**4.6** Dos equipos de la misma zona tienen la IP `192.168.50.20/26`. La conexión va y viene.

**4.7** Un PC tiene `192.168.50.200/26` y puerta de enlace `192.168.50.255`.

**4.8** Un PC de la zona `.64/26` se ha configurado como `192.168.50.100/27`, con puerta de enlace `192.168.50.65`. No sale a Internet.

**4.9** El router tiene dos interfaces: `192.168.50.1/26` y `192.168.50.33/27`. No deja configurar la segunda.

**4.10** Un portátil muestra la IP `169.254.23.8/16` y no llega al servidor.

---

## ✅ Antes de entregar

- [ ] La dirección de red y la de broadcast no están asignadas a ningún equipo.
- [ ] La puerta de enlace pertenece a la misma subred que el equipo.
- [ ] Las subredes no se solapan.
- [ ] He escrito los cálculos, no solo el resultado.
