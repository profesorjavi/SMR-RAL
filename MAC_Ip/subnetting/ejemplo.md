Vamos a realizar el subnetting partiendo de la red **192.168.1.0/24** y dividiéndola en subredes de tamaño `/26`.

El objetivo es ver cómo una red `/24` se divide en **4 subredes&#x20;**`/26`, mostrando todas las direcciones IP y su agrupación.

## **1. Datos de la red inicial**

Red original: `192.168.1.0/24`

| Concepto            | Valor         |
| ------------------- | ------------- |
| Dirección de red    | 192.168.1.0   |
| Prefijo CIDR        | /24           |
| Máscara decimal     | 255.255.255.0 |
| Bits de red         | 24            |
| Bits de host        | 8             |
| Direcciones totales | 256           |
| Hosts utilizables   | 254           |
| Broadcast           | 192.168.1.255 |

## **2. División en subredes /26**

Queremos pasar de `/24` a `/26`.

Esto significa que utilizamos 2 bits adicionales para identificar las subredes.

\\[ 2^2=4 \text{ subredes} \\]

Cada subred tendrá:

\\[ 2^{32-26}=64 \text{ direcciones} \\]

De las cuales:

- 1 dirección identifica la red.
- 62 direcciones se pueden asignar a equipos.
- 1 dirección es el broadcast.

La nueva máscara será:

```
/26 = 255.255.255.192
```

En binario:

```
11111111.11111111.11111111.11000000
```

El salto entre subredes es:

\\[ 256-192=64 \\]

Por tanto, las subredes comenzarán en `.0`, `.64`, `.128` y `.192`.

## **3. Las cuatro subredes resultantes**

**Subred 1: 192.168.1.0/26**

192.168.1.0 – 192.168.1.63

- Dirección de red: `192.168.1.0`
- Primer host: `192.168.1.1`
- Último host: `192.168.1.62`
- Broadcast: `192.168.1.63`

  **Subred 2: 192.168.1.64/26**

  192.168.1.64 – 192.168.1.127
- Dirección de red: `192.168.1.64`
- Primer host: `192.168.1.65`
- Último host: `192.168.1.126`
- Broadcast: `192.168.1.127`

  **Subred 3: 192.168.1.128/26**

  192.168.1.128 – 192.168.1.191
- Dirección de red: `192.168.1.128`
- Primer host: `192.168.1.129`
- Último host: `192.168.1.190`
- Broadcast: `192.168.1.191`

  **Subred 4: 192.168.1.192/26**

  192.168.1.192 – 192.168.1.255
- Dirección de red: `192.168.1.192`
- Primer host: `192.168.1.193`
- Último host: `192.168.1.254`
- Broadcast: `192.168.1.255`

## **4. Todas las direcciones IP agrupadas**

La siguiente tabla muestra las 256 direcciones IP, agrupadas en las cuatro subredes.

| Rango de direcciones          | Subred | Tipo      |
| ----------------------------- | ------ | --------- |
| 192.168.1.0                   | 1      | Red       |
| 192.168.1.1 – 192.168.1.62    | 1      | Hosts     |
| 192.168.1.63                  | 1      | Broadcast |
| 192.168.1.64                  | 2      | Red       |
| 192.168.1.65 – 192.168.1.126  | 2      | Hosts     |
| 192.168.1.127                 | 2      | Broadcast |
| 192.168.1.128                 | 3      | Red       |
| 192.168.1.129 – 192.168.1.190 | 3      | Hosts     |
| 192.168.1.191                 | 3      | Broadcast |
| 192.168.1.192                 | 4      | Red       |
| 192.168.1.193 – 192.168.1.254 | 4      | Hosts     |
| 192.168.1.255                 | 4      | Broadcast |

## **5. Representación visual de las 256 direcciones**

**Red original: 192.168.1.0/24**

**Subred 1**

# **.0 – .63**

64 direcciones

**Subred 2**

# **.64 – .127**

64 direcciones

**Subred 3**

# **.128 – .191**

64 direcciones

**Subred 4**

# **.192 – .255**

64 direcciones

## **6. Comparación de la red inicial y las subredes**

| Concepto            | Red inicial   | Cada subred     |
| ------------------- | ------------- | --------------- |
| CIDR                | /24           | /26             |
| Máscara             | 255.255.255.0 | 255.255.255.192 |
| Bits de host        | 8             | 6               |
| Direcciones totales | 256           | 64              |
| Hosts utilizables   | 254           | 62              |
| Número de redes     | 1             | 4               |

## **7. Todas las IP, de forma interactiva**

Puedes seleccionar una subred para consultar sus direcciones y comprobar cuáles son la dirección de red, los hosts y el broadcast.

**Selecciona una subred**

Subred 1

Subred 2

Subred 3

Subred 4

## **192.168.1.0/26**

| Dirección de red | **192.168.1.0**  |
| ---------------- | ---------------- |
| 192.168.1.1      | Host             |
| 192.168.1.2      | Host             |
| 192.168.1.3      | Host             |
| 192.168.1.4      | Host             |
| 192.168.1.5      | Host             |
| 192.168.1.6      | Host             |
| 192.168.1.7      | Host             |
| 192.168.1.8      | Host             |
| 192.168.1.9      | Host             |
| 192.168.1.10     | Host             |
| 192.168.1.11     | Host             |
| 192.168.1.12     | Host             |
| 192.168.1.13     | Host             |
| 192.168.1.14     | Host             |
| 192.168.1.15     | Host             |
| 192.168.1.16     | Host             |
| 192.168.1.17     | Host             |
| 192.168.1.18     | Host             |
| 192.168.1.19     | Host             |
| 192.168.1.20     | Host             |
| 192.168.1.21     | Host             |
| 192.168.1.22     | Host             |
| 192.168.1.23     | Host             |
| 192.168.1.24     | Host             |
| 192.168.1.25     | Host             |
| 192.168.1.26     | Host             |
| 192.168.1.27     | Host             |
| 192.168.1.28     | Host             |
| 192.168.1.29     | Host             |
| 192.168.1.30     | Host             |
| 192.168.1.31     | Host             |
| 192.168.1.32     | Host             |
| 192.168.1.33     | Host             |
| 192.168.1.34     | Host             |
| 192.168.1.35     | Host             |
| 192.168.1.36     | Host             |
| 192.168.1.37     | Host             |
| 192.168.1.38     | Host             |
| 192.168.1.39     | Host             |
| 192.168.1.40     | Host             |
| 192.168.1.41     | Host             |
| 192.168.1.42     | Host             |
| 192.168.1.43     | Host             |
| 192.168.1.44     | Host             |
| 192.168.1.45     | Host             |
| 192.168.1.46     | Host             |
| 192.168.1.47     | Host             |
| 192.168.1.48     | Host             |
| 192.168.1.49     | Host             |
| 192.168.1.50     | Host             |
| 192.168.1.51     | Host             |
| 192.168.1.52     | Host             |
| 192.168.1.53     | Host             |
| 192.168.1.54     | Host             |
| 192.168.1.55     | Host             |
| 192.168.1.56     | Host             |
| 192.168.1.57     | Host             |
| 192.168.1.58     | Host             |
| 192.168.1.59     | Host             |
| 192.168.1.60     | Host             |
| 192.168.1.61     | Host             |
| 192.168.1.62     | Host             |
| Broadcast        | **192.168.1.63** |

Te lo dejo en formato Markdown, organizado en tablas por subred `/26`, listo para copiar en GitHub o en tus apuntes.

He mantenido todas las direcciones IP y he separado la dirección de red, los hosts y el broadcast.

## **Subred 2: 192.168.1.64/26**

| Dirección IP  | Tipo             |
| ------------- | ---------------- |
| 192.168.1.64  | Dirección de red |
| 192.168.1.65  | Host             |
| 192.168.1.66  | Host             |
| 192.168.1.67  | Host             |
| 192.168.1.68  | Host             |
| 192.168.1.69  | Host             |
| 192.168.1.70  | Host             |
| 192.168.1.71  | Host             |
| 192.168.1.72  | Host             |
| 192.168.1.73  | Host             |
| 192.168.1.74  | Host             |
| 192.168.1.75  | Host             |
| 192.168.1.76  | Host             |
| 192.168.1.77  | Host             |
| 192.168.1.78  | Host             |
| 192.168.1.79  | Host             |
| 192.168.1.80  | Host             |
| 192.168.1.81  | Host             |
| 192.168.1.82  | Host             |
| 192.168.1.83  | Host             |
| 192.168.1.84  | Host             |
| 192.168.1.85  | Host             |
| 192.168.1.86  | Host             |
| 192.168.1.87  | Host             |
| 192.168.1.88  | Host             |
| 192.168.1.89  | Host             |
| 192.168.1.90  | Host             |
| 192.168.1.91  | Host             |
| 192.168.1.92  | Host             |
| 192.168.1.93  | Host             |
| 192.168.1.94  | Host             |
| 192.168.1.95  | Host             |
| 192.168.1.96  | Host             |
| 192.168.1.97  | Host             |
| 192.168.1.98  | Host             |
| 192.168.1.99  | Host             |
| 192.168.1.100 | Host             |
| 192.168.1.101 | Host             |
| 192.168.1.102 | Host             |
| 192.168.1.103 | Host             |
| 192.168.1.104 | Host             |
| 192.168.1.105 | Host             |
| 192.168.1.106 | Host             |
| 192.168.1.107 | Host             |
| 192.168.1.108 | Host             |
| 192.168.1.109 | Host             |
| 192.168.1.110 | Host             |
| 192.168.1.111 | Host             |
| 192.168.1.112 | Host             |
| 192.168.1.113 | Host             |
| 192.168.1.114 | Host             |
| 192.168.1.115 | Host             |
| 192.168.1.116 | Host             |
| 192.168.1.117 | Host             |
| 192.168.1.118 | Host             |
| 192.168.1.119 | Host             |
| 192.168.1.120 | Host             |
| 192.168.1.121 | Host             |
| 192.168.1.122 | Host             |
| 192.168.1.123 | Host             |
| 192.168.1.124 | Host             |
| 192.168.1.125 | Host             |
| 192.168.1.126 | Host             |
| 192.168.1.127 | Broadcast        |

## **Subred 3: 192.168.1.128/26**

| Dirección IP  | Tipo             |
| ------------- | ---------------- |
| 192.168.1.128 | Dirección de red |
| 192.168.1.129 | Host             |
| 192.168.1.130 | Host             |
| 192.168.1.131 | Host             |
| 192.168.1.132 | Host             |
| 192.168.1.133 | Host             |
| 192.168.1.134 | Host             |
| 192.168.1.135 | Host             |
| 192.168.1.136 | Host             |
| 192.168.1.137 | Host             |
| 192.168.1.138 | Host             |
| 192.168.1.139 | Host             |
| 192.168.1.140 | Host             |
| 192.168.1.141 | Host             |
| 192.168.1.142 | Host             |
| 192.168.1.143 | Host             |
| 192.168.1.144 | Host             |
| 192.168.1.145 | Host             |
| 192.168.1.146 | Host             |
| 192.168.1.147 | Host             |
| 192.168.1.148 | Host             |
| 192.168.1.149 | Host             |
| 192.168.1.150 | Host             |
| 192.168.1.151 | Host             |
| 192.168.1.152 | Host             |
| 192.168.1.153 | Host             |
| 192.168.1.154 | Host             |
| 192.168.1.155 | Host             |
| 192.168.1.156 | Host             |
| 192.168.1.157 | Host             |
| 192.168.1.158 | Host             |
| 192.168.1.159 | Host             |
| 192.168.1.160 | Host             |
| 192.168.1.161 | Host             |
| 192.168.1.162 | Host             |
| 192.168.1.163 | Host             |
| 192.168.1.164 | Host             |
| 192.168.1.165 | Host             |
| 192.168.1.166 | Host             |
| 192.168.1.167 | Host             |
| 192.168.1.168 | Host             |
| 192.168.1.169 | Host             |
| 192.168.1.170 | Host             |
| 192.168.1.171 | Host             |
| 192.168.1.172 | Host             |
| 192.168.1.173 | Host             |
| 192.168.1.174 | Host             |
| 192.168.1.175 | Host             |
| 192.168.1.176 | Host             |
| 192.168.1.177 | Host             |
| 192.168.1.178 | Host             |
| 192.168.1.179 | Host             |
| 192.168.1.180 | Host             |
| 192.168.1.181 | Host             |
| 192.168.1.182 | Host             |
| 192.168.1.183 | Host             |
| 192.168.1.184 | Host             |
| 192.168.1.185 | Host             |
| 192.168.1.186 | Host             |
| 192.168.1.187 | Host             |
| 192.168.1.188 | Host             |
| 192.168.1.189 | Host             |
| 192.168.1.190 | Host             |
| 192.168.1.191 | Broadcast        |

## **Subred 4: 192.168.1.192/26**

| Dirección IP  | Tipo             |
| ------------- | ---------------- |
| 192.168.1.192 | Dirección de red |
| 192.168.1.193 | Host             |
| 192.168.1.194 | Host             |
| 192.168.1.195 | Host             |
| 192.168.1.196 | Host             |
| 192.168.1.197 | Host             |
| 192.168.1.198 | Host             |
| 192.168.1.199 | Host             |
| 192.168.1.200 | Host             |
| 192.168.1.201 | Host             |
| 192.168.1.202 | Host             |
| 192.168.1.203 | Host             |
| 192.168.1.204 | Host             |
| 192.168.1.205 | Host             |
| 192.168.1.206 | Host             |
| 192.168.1.207 | Host             |
| 192.168.1.208 | Host             |
| 192.168.1.209 | Host             |
| 192.168.1.210 | Host             |
| 192.168.1.211 | Host             |
| 192.168.1.212 | Host             |
| 192.168.1.213 | Host             |
| 192.168.1.214 | Host             |
| 192.168.1.215 | Host             |
| 192.168.1.216 | Host             |
| 192.168.1.217 | Host             |
| 192.168.1.218 | Host             |
| 192.168.1.219 | Host             |
| 192.168.1.220 | Host             |
| 192.168.1.221 | Host             |
| 192.168.1.222 | Host             |
| 192.168.1.223 | Host             |
| 192.168.1.224 | Host             |
| 192.168.1.225 | Host             |
| 192.168.1.226 | Host             |
| 192.168.1.227 | Host             |
| 192.168.1.228 | Host             |
| 192.168.1.229 | Host             |
| 192.168.1.230 | Host             |
| 192.168.1.231 | Host             |
| 192.168.1.232 | Host             |
| 192.168.1.233 | Host             |
| 192.168.1.234 | Host             |
| 192.168.1.235 | Host             |
| 192.168.1.236 | Host             |
| 192.168.1.237 | Host             |
| 192.168.1.238 | Host             |
| 192.168.1.239 | Host             |
| 192.168.1.240 | Host             |
| 192.168.1.241 | Host             |
| 192.168.1.242 | Host             |
| 192.168.1.243 | Host             |
| 192.168.1.244 | Host             |
| 192.168.1.245 | Host             |
| 192.168.1.246 | Host             |
| 192.168.1.247 | Host             |
| 192.168.1.248 | Host             |
| 192.168.1.249 | Host             |
| 192.168.1.250 | Host             |
| 192.168.1.251 | Host             |
| 192.168.1.252 | Host             |
| 192.168.1.253 | Host             |
| 192.168.1.254 | Host             |
| 192.168.1.255 | Broadcast        |


64 direcciones en total: 1 de red, 62 de host y 1 de broadcast.

**Conclusión didáctica:** al pasar de `/24` a `/26`, tomamos 2 bits de la parte de hosts para crear subredes. Así conseguimos 4 redes independientes, cada una con 64 direcciones y 62 direcciones asignables a dispositivos.
