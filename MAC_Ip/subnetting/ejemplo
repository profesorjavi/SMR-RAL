**192.68.1.0/26**

La máscara `/26` significa que tenemos 26 bits para identificar la red y 6 bits para identificar los equipos.

| Concepto            | Valor           |
| ------------------- | --------------- |
| Dirección de red    | 192.68.1.0      |
| Prefijo CIDR        | /26             |
| Máscara decimal     | 255.255.255.192 |
| Bits de red         | 26              |
| Bits de host        | 6               |
| Direcciones totales | 64              |
| Hosts utilizables   | 62              |

El último octeto de la máscara en binario es:

`11000000` = 192

Por tanto, el tamaño del bloque es:

\\[ 256-192=64 \\]

Esto significa que las redes avanzan de 64 en 64.

## **2. División en subredes /28**

Vamos a dividir la red original `/26` en cuatro subredes `/28`.

Al pasar de `/26` a `/28`, utilizamos 2 bits adicionales para identificar las subredes.

\\[ 2^2=4 \text{ subredes} \\]

Cada subred tendrá:

\\[ 2^{(32-28)}=16 \text{ direcciones} \\]

De esas 16 direcciones, 14 serán utilizables para equipos.

## **3. Las cuatro subredes**

**Subred 1 — 192.68.1.0/28**

16 direcciones

- Dirección de red: `192.68.1.0`
- Primer host: `192.68.1.1`
- Último host: `192.68.1.14`
- Broadcast: `192.68.1.15`

  **Subred 2 — 192.68.1.16/28**

  16 direcciones
- Dirección de red: `192.68.1.16`
- Primer host: `192.68.1.17`
- Último host: `192.68.1.30`
- Broadcast: `192.68.1.31`

  **Subred 3 — 192.68.1.32/28**

  16 direcciones
- Dirección de red: `192.68.1.32`
- Primer host: `192.68.1.33`
- Último host: `192.68.1.46`
- Broadcast: `192.68.1.47`

  **Subred 4 — 192.68.1.48/28**

  16 direcciones
- Dirección de red: `192.68.1.48`
- Primer host: `192.68.1.49`
- Último host: `192.68.1.62`
- Broadcast: `192.68.1.63`

## **4. Todas las direcciones IP agrupadas**

Esta tabla muestra las 64 direcciones IP de la red original y su distribución en las cuatro subredes.

| IP             | Subred | Tipo      |
| -------------- | ------ | --------- |
| 192.68.1.0     | 1      | Red       |
| 192.68.1.1     | 1      | Host      |
| 192.68.1.2     | 1      | Host      |
| 192.68.1.3     | 1      | Host      |
| 192.68.1.4     | 1      | Host      |
| 192.68.1.5     | 1      | Host      |
| 192.68.1.6     | 1      | Host      |
| 192.68.1.7     | 1      | Host      |
| 192.68.1.8     | 1      | Host      |
| 192.68.1.9     | 1      | Host      |
| 192.68.1.10    | 1      | Host      |
| 192.68.1.11    | 1      | Host      |
| 192.68.1.12    | 1      | Host      |
| 192.68.1.13    | 1      | Host      |
| 192.68.1.14    | 1      | Host      |
| 192.68.1.15    | 1      | Broadcast |
| 192.68.1.16    | 2      | Red       |
| 192.68.1.17–30 | 2      | Hosts     |
| 192.68.1.31    | 2      | Broadcast |
| 192.68.1.32    | 3      | Red       |
| 192.68.1.33–46 | 3      | Hosts     |
| 192.68.1.47    | 3      | Broadcast |
| 192.68.1.48    | 4      | Red       |
| 192.68.1.49–62 | 4      | Hosts     |
| 192.68.1.63    | 4      | Broadcast |

## **5. Representación visual de la agrupación**

**192.68.1.0/26 — 64 direcciones**

Subred 1

Subred 2

Subred 3

Subred 4

| Subred | Rango completo |
| ------ | -------------- |
| 1      | .0 – .15       |
| 2      | .16 – .31      |
| 3      | .32 – .47      |
| 4      | .48 – .63      |

## **6. Resumen para recordar**

| Prefijo | Direcciones totales | Hosts utilizables |
| ------- | ------------------- | ----------------- |
| /26     | 64                  | 62                |
| /27     | 32                  | 30                |
| /28     | 16                  | 14                |
| /29     | 8                   | 6                 |
| /30     | 4                   | 2                 |
