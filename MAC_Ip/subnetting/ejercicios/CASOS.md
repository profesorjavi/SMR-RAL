# 🧠 ByteFest: casos de diseño

**¿Cuántas subredes y de qué tamaño?** Subnetting FLSM con CIDR a partir de requisitos reales.

## 📋 Reglas del juego

1. Cada red separada físicamente o por función necesita **su propia subred**, incluidos los **enlaces entre routers**.
2. Cada dispositivo necesita una IP, y **la puerta de enlace también** (una por LAN). Un enlace entre dos routers usa 2.
3. Todas las subredes tienen **el mismo tamaño** (FLSM), así que manda la más grande.
4. Si sirven varios prefijos, elige el que **pida prestados menos bits**.

## ✏️ Para cada caso, responde

- **a)** ¿Cuántas subredes necesitas?
- **b)** ¿Cuántas direcciones necesita la subred más grande?
- **c)** ¿Cuántos bits pides prestados y qué prefijo y máscara resultan?
- **d)** ¿Cuántos hosts admite cada subred y cuántas subredes quedan libres?
- **e)** La pregunta propia del caso.

---

## 🟢 Caso 1: La academia

Una academia tiene **3 aulas** independientes, cada una con **20 ordenadores**. Quieren que cada aula sea una subred. Disponen de la red `192.168.1.0/24`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 2.

## 🟢 Caso 2: La clínica

En una clínica quieren separar el tráfico. En recepción hay 5 equipos, en las consultas 12, en administración 8 y en la sala de servidores 3. Además, se ofrece wifi a un máximo de 25 pacientes a la vez, aislada del resto. Red disponible: `192.168.10.0/24`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 4.

## 🟢 Caso 3: El instituto

El departamento de informática tiene **4 aulas**. En cada una hay 30 puestos de alumnado, el PC del profesor y una impresora en red. Cada aula debe estar aislada de las demás. Red disponible: `192.168.20.0/24`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 3.

## 🟡 Caso 4: La asesoría que crece

Una asesoría tiene **5 departamentos**, cada uno en su subred. El más grande tiene 40 personas, y cada una usa un ordenador y un teléfono IP. El año que viene abrirán **2 departamentos** más y no quieren rehacer el direccionamiento. Red disponible: `172.16.0.0/22`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 6.

## 🟡 Caso 5: El hotel

Un hotel tiene **3 plantas** con 20 habitaciones cada una. En cada habitación puede haber hasta 3 dispositivos conectados, y cada planta es una subred. Aparte, hay una subred para los 10 equipos de recepción y oficinas y otra para las 30 cámaras de seguridad. Red disponible: `192.168.0.0/23`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 5.

## 🟠 Caso 6: Dos sedes

Una empresa tiene dos sedes, cada una con su router, unidos por un enlace dedicado. La sede A tiene Ventas (25 equipos) y Contabilidad (10). La sede B tiene Taller (18), Almacén (6) y Dirección (4). Red disponible: `192.168.30.0/24`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 6.

## 🟠 Caso 7: El triángulo logístico

Una empresa tiene **3 naves**, cada una con un router, y cada router está conectado directamente con los otros dos. La nave 1 tiene una LAN de oficinas (14 equipos) y otra de escáneres (28). La nave 2 tiene una LAN de 20 equipos y la nave 3 una de 9. Red disponible: `192.168.40.0/24`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 7.

## 🔴 Caso 8: El campus

Un campus necesita una subred para cada uno de sus **12 laboratorios**, otra para cada una de sus **4 bibliotecas** y una para administración. La biblioteca central admite 500 usuarios simultáneos y es la subred más grande. Red disponible: `10.10.0.0/16`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 17.

## 🔴 Caso 9: El ayuntamiento

Un ayuntamiento quiere una subred por edificio. Hoy son **20 edificios** y el mayor tiene 300 equipos. Se prevé construir 6 edificios más y que el número de equipos crezca un 30 %. Red disponible: `172.16.0.0/16`.

**e)** Indica la red, el rango utilizable y el broadcast de la subred n.º 26.

## 🔥 Caso 10: El festival imposible

La organización de un festival pide **6 zonas** separadas, con 50 dispositivos en cada una, y asegura que con la red `192.168.50.0/24` es suficiente. Comprueba si tiene razón y, si no, propón el bloque más pequeño que sirva.

**e)** ¿Es posible? Justifícalo y, si no lo es, indica qué prefijo de red pedirías.
