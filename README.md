<div align="center">
# 🚗 Robot móvil ESP32 con brújula, detección de colores, obstáculos y asistente de voz **IRIS**
 
**Laboratorio de Microcontroladores · Ingeniería Mecatrónica · Universidad Militar Nueva Granada · 2026-2**
 
![MicroPython](https://img.shields.io/badge/Firmware-MicroPython-2B2728?logo=micropython)
![ESP32-S3](https://img.shields.io/badge/Carro-ESP32--S3-E7352C?logo=espressif&logoColor=white)
![ESP-NOW](https://img.shields.io/badge/Enlace-ESP--NOW-0A7BBB)
![Streamlit](https://img.shields.io/badge/App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Python](https://img.shields.io/badge/PC-Python%203.10%2B-3776AB?logo=python&logoColor=white)
 
Ana Sofía Aguirre Londoño (7004627) · Alix Estefanía Maldonado (7004640)
Profesor: Diego Alejandro Barragán
 
<img src="carro_real_pista2.jpg" width="620" alt="Robot móvil sobre la pista #2">
*El robot construido siguiendo la franja azul de la pista #2.*
 
</div>
---
 
## 📑 Contenido
 
1. [Resumen](#-resumen)
2. [Qué hace el robot](#-qué-hace-el-robot)
3. [Del diseño (Corte 2) al robot construido](#-del-diseño-corte-2-al-robot-construido)
4. [Arquitectura del sistema](#-arquitectura-del-sistema)
5. [Fase de potencia](#-fase-de-potencia)
6. [Fase eléctrica y electrónica](#-fase-eléctrica-y-electrónica)
7. [Conexiones](#-conexiones)
8. [Fase mecánica](#-fase-mecánica)
9. [Comunicación maestro-esclavo (ESP-NOW)](#-comunicación-maestro-esclavo-esp-now)
10. [Funcionamiento del firmware del carro](#-funcionamiento-del-firmware-del-carro)
11. [Funcionamiento del firmware del maestro](#-funcionamiento-del-firmware-del-maestro)
12. [Aplicación en Streamlit y asistente IRIS](#-aplicación-en-streamlit-y-asistente-iris)
13. [Práctica en la pista #2](#-práctica-en-la-pista-2)
14. [Problemas encontrados y soluciones](#-problemas-encontrados-y-soluciones)
15. [Estructura del repositorio](#-estructura-del-repositorio)
16. [Instalación y uso](#-instalación-y-uso)
17. [Parámetros ajustables](#-parámetros-ajustables)
18. [Limitaciones y trabajo futuro](#-limitaciones-y-trabajo-futuro)
19. [Referencias](#-referencias)
20. [Anexos](#-anexos)
---
 
## 🧭 Resumen
 
El proyecto es un robot móvil terrestre controlado por microcontroladores ESP32. Se mueve en **modo manual** (botones de la app o voz) y en **modo autónomo**: sigue una pista de colores, **esquiva obstáculos** con un sensor ultrasónico y se orienta con una **brújula digital**. Todas sus variables (rumbo actual y deseado, distancia, color del piso, estado, velocidad de cada motor) se muestran en tiempo real en una aplicación en **Streamlit**. En esa aplicación, el asistente de voz **IRIS** (*Inteligencia de Rumbo, Imagen y Sensores*) explica el proyecto, lee las variables en vivo y da órdenes al carro.
 
En el **primer entregable (Corte 2)** se diseñó la arquitectura: una sola ESP32 DevKit, comunicación Wi-Fi/HTTP, driver TB6612FNG, sensor de color TCS34725 y firmware en Arduino. Este repositorio documenta el **robot que finalmente se construyó** y compara cada fase (potencia, electrónica, mecánica y conexiones) con ese diseño. El robot final quedó con dos ESP32 en arquitectura **maestro-esclavo por ESP-NOW**, driver **L298N**, sensor de color **TCS3200** y firmware en **MicroPython**.
 
> **Alcance de la parte práctica.** El informe planteaba tres pistas (Tabla VI). Las tres se **simularon en PyBullet**, pero **la prueba física solo se pudo hacer en la pista #2**.
 
---
 
## ✨ Qué hace el robot
 
| Función | Cómo lo hace |
|---|---|
| 🕹️ **Control manual por pulsos** | Cada toque de una flecha (o cada orden de voz) mueve el carro 0,5 s (o gira 0,25 s) y se detiene solo |
| 🧭 **Modo autónomo** | Seguidor de borde con un solo sensor de color. La corrección crece mientras más tiempo lleva del mismo lado, así no se sale en las curvas cerradas |
| 🎨 **Detección de 6 colores** | Negro, blanco, rojo, amarillo, verde y azul. Usa los colores calibrados sobre la pista real, compara con el más parecido y marca *desconocido* las mezclas entre colores |
| 🚧 **Evasión de obstáculos** | Si el HC-SR04 mide menos de 25 cm, gira 55°, avanza al lado del obstáculo y vuelve al rumbo y a la pista |
| 🔙 **Recuperación de la pista** | Si pasa 1,5 s en blanco, **retrocede repitiendo al revés** sus últimos movimientos hasta volver a la franja |
| 🧲 **Brújula digital calibrada** | Corrige el campo de los imanes de los motores (centro y escala del círculo magnético) y fija el norte con la brújula del celular |
| 📡 **Enlace inalámbrico** | El carro va **con batería y sin cable**. Habla con el maestro por ESP-NOW y el maestro con el PC por USB |
| 🛰️ **Calibración sin cable** | Brújula (el carro gira solo 2 vueltas), rumbo y colores, todo desde la app |
| 🎙️ **IRIS por voz** | Escucha continua en el navegador, responde en voz alta, solo habla del carro y ejecuta órdenes |
| 🛑 **Seguridad** | Freno ante obstáculo en manual (BLOQUEADO) y parada si se pierde el enlace 2 s (SIN_ENLACE) |
 
---
 
## 🔁 Del diseño (Corte 2) al robot construido
 
| Aspecto | Diseño · Corte 2 (informe) | Robot construido | Motivo del cambio |
|---|---|---|---|
| Microcontrolador | 1 × ESP32 DevKit V1 | **2 placas**: ESP32-S3 en el carro + ESP32 (D0WD) maestro por USB | El carro anda sin cable y sin depender de una red Wi-Fi |
| Comunicación | Wi-Fi, servidor HTTP (`/estado`, `/cmd`) | **ESP-NOW** (carro ↔ maestro) + **USB serie** (maestro ↔ PC) | Menos latencia, no necesita router ni hotspot, alcance directo entre placas |
| Lenguaje del firmware | Arduino (C++) | **MicroPython** | Se carga y se depura desde VS Code con `mpremote`, sin compilar |
| Driver de motores | TB6612FNG (MOSFET) | **L298N** (bipolar) | Disponibilidad del módulo |
| Sensor de color | TCS34725 (I²C, filtro IR, LED) | **TCS3200** (frecuencia) | Disponibilidad. Se compensa con calibración sobre la pista real |
| Brújula | QMC5883L (GY-271) | **GY-273**: el código detecta solo HMC5883L, QMC5883L o QMC5883P | Se usa el módulo disponible sin cambiar el programa |
| Ultrasonido | HC-SR04, mediana de 5 | HC-SR04, **mediana de 3** | Menos retardo a 20 Hz |
| PWM de motores | 20 kHz, 8 bits | **1 kHz**, `duty_u16` (16 bits) | Frecuencia por defecto de MicroPython, suficiente para el L298N |
| Evasión | Gira 90°, avanza 0,9 s, regresa | Gira **55°**, avanza **1,3 s**, regresa al rumbo y busca la franja | Menor desvío en una pista angosta |
| Seguimiento de pista | Control de rumbo con brújula | **Seguidor de borde por color** (brújula solo para evasión y rumbo) | La pista tiene curvas: seguir un rumbo fijo no sirve |
| Chatbot | JARVIS con Google Gemini + reglas | **IRIS** con motor local por reglas y **voz continua** | Funciona sin internet ni claves |
| Seguridad de enlace | Parar a 1 s sin peticiones | Parar a **2 s** sin latidos del maestro | El maestro manda latido cada 0,5 s |
| Chasis | MDF 3 mm rectangular, 2 niveles, 2 ruedas + rueda loca | Chasis **circular de 2 niveles** en plástico azul, con **solo 2 llantas** motrices (sin rueda loca) | Montaje más rápido y más simple |
 
---
 
## 🏗️ Arquitectura del sistema
 
### Diseño del Corte 2
 
```mermaid
flowchart LR
    subgraph Robot["Robot (una sola placa)"]
        ESP["ESP32 DevKit V1<br/>servidor HTTP"]
        QMC["QMC5883L"] -- I²C --> ESP
        TCS["TCS34725"] -- I²C --> ESP
        US["HC-SR04"] -- GPIO --> ESP
        ESP -- PWM --> TB["TB6612FNG"] --> M["2 motores TT"]
    end
    ESP <-- "Wi-Fi · HTTP/JSON" --> APP["App Streamlit"]
    APP <--> J["JARVIS · Gemini"]
```
 
### Robot construido
 
```mermaid
flowchart LR
    subgraph Carro["🚗 Carro · ESP32-S3 (batería, sin cable)"]
        direction TB
        GY["GY-273<br/>brújula"] -- "I²C 8/9" --> S3
        TC["TCS3200<br/>color"] -- "frecuencia 10-14" --> S3
        HC["HC-SR04<br/>ultrasonido"] -- "TRIG 17 / ECHO 18" --> S3
        BT["Botón BOOT"] -- "GPIO 0" --> S3
        S3["ESP32-S3<br/>control y decisiones<br/>20 Hz"] -- "PWM 4/16 + dir 5,6,7,15" --> L298["L298N"] --> MOT["2 motores TT"]
    end
    subgraph PC["💻 Computador"]
        APP["Dashboard Streamlit"] <--> IRIS["🎙️ IRIS<br/>voz + reglas"]
    end
    S3 <-- "ESP-NOW · canal 1 · grupo 7<br/>telemetría 10 Hz / órdenes" --> MA["ESP32 maestro<br/>puente"]
    MA <-- "USB serie · JSON / texto" --> APP
    APP -. "Wi-Fi · https" .- CEL["📱 Celular"]
```
 
La decisión clave es que **el carro decide solo**. La ESP32-S3 lee los sensores, sigue la pista y esquiva sin depender del computador. El maestro es solo un puente: traduce entre ESP-NOW y USB. El dashboard observa el carro y le manda órdenes.
 
---
 
## ⚡ Fase de potencia
 
### Comparación
 
```mermaid
flowchart LR
    subgraph D["Diseño · Corte 2"]
        B1["2 × 18650<br/>7,4 V"] --> F1["Fusible 2 A<br/>+ interruptor"]
        F1 --> TB["TB6612FNG · VM<br/>MOSFET, caída ≈ 0,5 V"]
        F1 --> BK["Buck MP1584<br/>5 V · η ≈ 90 %"] --> E1["ESP32 + HC-SR04"]
        E1 -- "3,3 V" --> S1["Brújula, color,<br/>lógica del driver"]
    end
    subgraph R["Robot construido"]
        B2["Batería del carro"] --> L["L298N · 12V/VS<br/>bipolar, caída ≈ 2 V"]
        L -- "5 V (regulador del módulo)" --> E2["ESP32-S3 (5V/VIN)<br/>+ HC-SR04"]
        E2 -- "3,3 V" --> S2["GY-273, TCS3200"]
    end
```
 
| Parámetro | Diseño · Corte 2 | Robot construido | Consecuencia |
|---|---|---|---|
| Fuente | 2 × 18650 (7,4 V nominal) con fusible de 2 A e interruptor | Portapilas en la base inferior, detrás del L298N, conectado a su entrada de 12 V 📝 *completar: tipo y voltaje de las pilas* | — |
| Etapa de potencia | **TB6612FNG**: MOSFET, 1,2 A por canal, caída ≈ 0,5 V | **L298N**: transistores bipolares, 2 A por canal, caída ≈ 1,8–3 V | Con el L298N los motores reciben bastante menos voltaje que la batería |
| Regulación de la lógica | Buck MP1584 a 5 V, η ≈ 90 % | Regulador 5 V del propio L298N (o USB durante la programación) | El regulador lineal disipa más calor; con el motor arrancando puede caer el voltaje |
| Aislamiento de picos | Rama de motores separada del buck | Motores y lógica comparten el módulo | Hace falta **GND común** y cables cortos |
| PWM | 20 kHz (inaudible), 8 bits | 1 kHz, 16 bits (`duty_u16 = abs(v) · 655`) | Se oye un zumbido leve en los motores |
| Medición de batería | Divisor 20 k / 10 k al ADC (GPIO 34) | No implementada | Trabajo futuro |
 
**Cómo se compensó la caída del L298N en el código:** como el puente pierde voltaje, los motores **no arrancan con poca potencia** (zumban pero no giran). Girar en su sitio exige aún más fuerza, y por eso al principio el carro se quedaba quieto en las curvas. La función `compensar()` sube cualquier orden pequeña al mínimo que mueve el motor:
 
```python
VEL_MIN = 40        # % mínimo para que una llanta se mueva
VEL_GIRO_MIN = 65   # % mínimo al girar en su sitio (una llanta adelante y otra atrás)
```
 
> ⚠️ **Importante:** si la S3 solo se alimenta por USB, al desconectarla se apaga y el dashboard muestra *"El maestro no recibe datos del carro"*. Para andar sin cable debe recibir **5 V de la batería** (por ejemplo, salida 5V del L298N → pin 5V/VIN de la S3) con **GND común**.
 
---
 
## 🔌 Fase eléctrica y electrónica
 
### Esquema eléctrico del diseño (Corte 2)
 
<img src="esquema_electrico_diseno.png" width="820" alt="Esquema eléctrico del diseño">
### Sensores: diseño vs construido
 
| Función | Diseño | Construido | Interfaz real | Procesamiento en el firmware |
|---|---|---|---|---|
| Rumbo | QMC5883L (GY-271) | **GY-273** (HMC5883L / QMC5883L / QMC5883P) | I²C a 100 kHz, SDA 8 / SCL 9 | Detección automática por dirección (0x1E, 0x0D, 0x2C), calibración de centro y escala, norte fijado por el usuario |
| Color | TCS34725, R G B C por I²C | **TCS3200**, salida en frecuencia | S0–S3 y OUT a GPIO 10–14 | Mide alto + bajo de la onda con `time_pulse_us`, balance de blancos, HSV o vecino más cercano |
| Distancia | HC-SR04 | **HC-SR04** | TRIG 17, ECHO 18 por divisor 1 kΩ / 2 kΩ | `t · 0,0343 / 2`, mediana de 3, descarta < 2 cm |
| Potencia | TB6612FNG | **L298N** | ENA/ENB por PWM y IN1–IN4 por GPIO | Signo = sentido, módulo = ancho de pulso |
 
### Adaptación de niveles
 
El ECHO del HC-SR04 sale a **5 V** y la ESP32-S3 acepta **3,3 V**. El divisor (1 kΩ en serie y 2 kΩ a GND) lo baja a 3,3 V:
 
$$V_{GPIO} = 5\,\text{V}\cdot\frac{2\,\text{k}\Omega}{1\,\text{k}\Omega + 2\,\text{k}\Omega} \approx 3{,}3\,\text{V}$$
 
Si las resistencias se invierten, llegan unos 1,7 V: la S3 no detecta el eco y la distancia queda fija en 400 cm.
 
### TCS3200 frente a TCS34725
 
| | TCS34725 (diseño) | TCS3200 (construido) |
|---|---|---|
| Salida | Digital por I²C (16 bits por canal) | Onda cuadrada cuya frecuencia crece con la luz |
| Filtro IR | Sí | No: más sensible a la luz ambiente |
| Selección de canal | Registro | Pines S2/S3: rojo (0,0), verde (1,1), azul (0,1) |
| Escala de frecuencia | — | S0 = 1, S1 = 0 → 20 % |
| Montaje recomendado | 10 mm del piso con falda negra | Igual: **1–2 cm del piso, tapado de la luz de lado, adelante y centrado** |
 
---
 
## 🧷 Conexiones
 
### Carro · ESP32-S3 (esclavo)
 
| Módulo | Pin del módulo | Diseño (ESP32 DevKit + TB6612) | **Construido (ESP32-S3 + L298N)** |
|---|---|---|---|
| Motor izquierdo | PWM / dir 1 / dir 2 | PWMA 25 / AIN1 26 / AIN2 27 | **ENA 4 / IN1 5 / IN2 6** (salida OUT1/OUT2) |
| Motor derecho | PWM / dir 1 / dir 2 | PWMB 32 / BIN1 33 / BIN2 14 | **ENB 16 / IN3 7 / IN4 15** (salida OUT3/OUT4) |
| Driver | STBY | 13 | — (el L298N no tiene) |
| HC-SR04 | TRIG / ECHO | 5 / 18 | **17 / 18** (ECHO con divisor) |
| Brújula | SDA / SCL | 21 / 22 | **8 / 9** |
| Color | S0 / S1 / S2 / S3 / OUT | I²C 21/22 + LED 4 | **10 / 11 / 12 / 13 / 14** (OE a GND) |
| Batería | VBAT_SENSE | 34 | — |
| Botón | BOOT | — | **GPIO 0**: arranca / detiene el autónomo |
 
> 🔧 En el carro construido los motores quedaron **cruzados** (izquierdo en OUT3/OUT4). En lugar de recablear, se corrige por software con `INTERCAMBIAR_LADOS = True`.
 
### Maestro · ESP32 normal
 
Solo usa el **cable USB** al computador (CH340, `1a86:7523`, normalmente **COM3**). No lleva sensores. Su LED azul (GPIO 2) parpadea con cada dato del carro.
 
### Identificación de puertos en el PC
 
```powershell
python -m mpremote connect list
```
 
| Código USB | Placa |
|---|---|
| `1a86:7523` | Maestro (CH340) |
| `1a86:55d3` | ESP32-S3 por el conector **COM** (CH343) |
| `303a:4001` | ESP32-S3 por el conector **USB** nativo |
 
---
 
## 🔩 Fase mecánica
 
### Estructura real del robot construido
 
| Vista superior | Vista frontal |
|---|---|
| <img src="carro_vista_superior.jpg" width="360" alt="Vista superior del robot"> | <img src="carro_vista_frontal.jpg" width="360" alt="Vista frontal del robot"> |
 
El robot final **no se hizo con el chasis de MDF del diseño**. Se armó sobre un chasis **circular de dos niveles en plástico azul perforado**. La **potencia** (motores, L298N y pilas) va abajo y el **control** (ESP32-S3, brújula y protoboard) va arriba. Los módulos quedaron así:
 
| Zona | Qué lleva |
|---|---|
| **Debajo de la base inferior** | Los 2 motorreductores TT amarillos, uno a cada lado, con sus llantas en las ranuras laterales del disco |
| **Nivel inferior, al frente** | El **HC-SR04** dentro de una carcasa azul, mirando hacia adelante |
| **Nivel inferior, centro** | El **driver L298N**, justo **detrás del HC-SR04** |
| **Nivel inferior, atrás** | El **portapilas**, **detrás del L298N** |
| **Frente, abajo** | El **sensor de color TCS3200** mirando al piso, dentro de una **falda de cartón** forrada con cinta negra que bloquea la luz ambiente |
| **Nivel superior, al frente** | Una **protoboard** para repartir alimentación y señales |
| **Nivel superior, centro** | La **brújula GY-273** sobre una **torre azul**, elevada para alejarla del campo magnético de los motores |
| **Nivel superior, atrás** | La **ESP32-S3** sobre su tarjeta de expansión de pines (*GPIO extension board*), elevada con tornillos largos |
| **Llantas** | **Solo 2 llantas** de caucho con rin amarillo, una a cada lado sobre el mismo eje. **No se usó rueda loca** |
 
**Configuración de dos llantas.** La tracción es diferencial pura: cada llanta tiene su propio motor y el carro gira cambiando la velocidad de cada lado. Sin rueda loca, el carro se apoya en el eje de las dos llantas, y el reparto del peso decide hacia dónde se inclina. Esto explica algunos ajustes del firmware:
 
- **Velocidades moderadas** (`VEL_CURVA = 0.85`): una aceleración brusca hace cabecear el chasis hacia adelante o hacia atrás.
- **Giro en su sitio con una llanta adelante y la otra atrás** (`VEL_GIRO_MIN = 65`): el carro pivota sobre el centro del eje, sin el arrastre de una rueda loca.
- **Sensor de color adelante del eje:** cuando el carro gira, el sensor describe un arco y barre el borde de la franja.
### Modelo CAD del robot construido
 
Este modelo se reconstruyó a partir de fotos del robot real, con la misma presentación que el CAD del Corte 2 para poder compararlos. Las medidas son **aproximadas**.
 
| Vista frontal | Vista trasera |
|---|---|
| <img src="cad_real_frontal.png" width="380"> | <img src="cad_real_trasera.png" width="380"> |
 
<div align="center">
<img src="cad_real_nivel_inferior.png" width="460" alt="Nivel inferior del robot construido">
*Nivel inferior sin la base superior: el HC-SR04 al frente, el L298N detrás y el portapilas atrás. Los motores van debajo de la base.*
</div>
<div align="center">
<img src="cad_real_lateral.png" width="520" alt="Vista lateral del robot construido">
*Vista lateral: el carro se apoya solo en sus **dos llantas**, sin rueda loca. Al frente se ven el HC-SR04 entre los dos niveles y, abajo, la falda del sensor de color.*
</div>
| Plano 1 · base inferior (real) | Plano 2 · base superior (real) |
|---|---|
| <img src="plano_real_base_inferior.png" width="430"> | <img src="plano_real_base_superior.png" width="430"> |
 
### Diseño CAD (Corte 2)
 
| Vista frontal | Vista trasera |
|---|---|
| <img src="cad_frontal.png" width="380"> | <img src="cad_trasera.png" width="380"> |
 
| Plano 1 · base inferior | Plano 2 · base superior |
|---|---|
| <img src="plano1_base_inferior.png" width="430"> | <img src="plano2_base_superior.png" width="330"> |
 
<img src="plano3_lateral.png" width="560" alt="Plano 3, vista lateral">
### Comparación: diseño vs. robot construido
 
| Aspecto | Diseño · Corte 2 | Robot construido |
|---|---|---|
| Chasis | 2 bases rectangulares de MDF 3 mm cortadas en láser (195 × 132 y 175 × 132 mm), separadores M3 de latón de 40 mm | 2 discos **circulares** de plástico azul perforado, unidos con columnas |
| Dimensiones | 209 × 198 × 153 mm | ≈ Ø180 mm, 2 niveles separados 50 mm, ≈ 140 mm de alto (aprox.) 📝 *verificar con regla* |
| Llantas | 2 llantas motrices de 65 mm + **rueda loca** de bola (3 apoyos) | **Solo 2 llantas** motrices de caucho, **sin rueda loca** |
| Tracción | Diferencial, 2 motores TT 1:48 | Diferencial, 2 motores TT amarillos |
| Apoyo y estabilidad | 3 puntos de apoyo, estable en reposo | 2 apoyos sobre el eje; la estabilidad depende del reparto del peso |
| Potencia | Portapilas 2 × 18650 y TB6612FNG en la base inferior | **L298N** detrás del HC-SR04 y **portapilas** detrás del L298N, en la base inferior; motores debajo |
| Controlador | ESP32 DevKit en la base superior | ESP32-S3 sobre tarjeta de expansión, elevada con tornillos en la parte trasera |
| Cableado | — | Protoboard en el nivel superior para repartir alimentación y señales |
| Brújula | Torre de nailon de 60 mm, a ~110 mm de los motores | GY-273 sobre una **torre azul** en el nivel superior; igual se **calibra montada** por la cercanía a los motores |
| Sensor de color | Al frente, por debajo, a 10 mm del piso, con falda negra | Al frente, mirando al piso, **adelante del eje**, con **falda de cartón y cinta negra** |
| Ultrasonido | Al frente, centrado, a 57 mm del piso | Al frente, centrado, en carcasa entre los dos niveles |
| Materiales no magnéticos | Latón y nailon para no alterar la brújula | Torre para alejar la brújula + **calibración de hierro duro** en el firmware |
 
La idea del diseño se conservó: el ultrasonido y el color al frente, la brújula elevada y aislada, y la electrónica arriba. Lo que cambió fue el material y la forma del chasis, y que se eliminó la rueda loca.
 
**Por qué importa la posición del sensor de color:** el seguidor de borde corrige girando. Si el sensor estuviera **sobre el eje de las ruedas**, girar en su sitio no lo movería y el carro nunca encontraría el borde. Con el sensor **adelante**, cada giro lo lleva en arco sobre el borde de la franja.
 
---
 
## 📡 Comunicación maestro-esclavo (ESP-NOW)
 
### Flujo de mensajes
 
```mermaid
sequenceDiagram
    autonumber
    participant C as 🚗 Carro ESP32-S3
    participant M as 🔌 Maestro ESP32
    participant P as 💻 Dashboard / IRIS
    loop cada 100 ms
        C->>M: Telemetría (29 bytes, broadcast)
        M->>P: Línea JSON por USB
    end
    loop cada 500 ms
        M->>C: Latido (acción 10)
    end
    P->>M: texto adelante + salto de línea
    M->>C: Comando · se envía 3 veces con la misma secuencia
    Note over C: Descarta copias repetidas<br/>y ejecuta un pulso de 0,5 s
    Note over C: Sin latido por 2 s en manual → SIN_ENLACE (para)
    Note over M: Sin datos por 1,5 s → avisa conectado false
```
 
Las dos placas usan `GRUPO = 7` y `CANAL = 1`, y envían a la dirección de difusión `FF:FF:FF:FF:FF:FF`. Cada mensaje lleva el grupo, así que otros grupos en el mismo laboratorio no interfieren.
 
### Formato de la telemetría (carro → maestro), `<BBBBBBBBbbBHfffI` · 29 bytes
 
| Campo | Tipo | Bytes | Contenido |
|---|---|---|---|
| tipo · grupo | `B B` | 2 | 1 = telemetría · 7 |
| modo · estado · color | `B B B` | 3 | Códigos (tablas abajo) |
| r · g · b | `B B B` | 3 | RGB normalizado al blanco (0–255) |
| vel_izq · vel_der | `b b` | 2 | −100 a 100 % |
| velocidad | `B` | 1 | Velocidad configurada (%) |
| evasiones | `H` | 2 | Obstáculos esquivados |
| rumbo · rumbo_deseado · distancia | `f f f` | 12 | °, °, cm |
| ms | `I` | 4 | Tiempo desde el arranque |
 
### Formato de un comando (maestro → carro), `<BBBhH` · 7 bytes
 
`tipo (2) · grupo · acción · valor (int16) · secuencia (uint16)`
 
| Código | Acción | Código | Acción |
|---|---|---|---|
| 0 | detener | 7 | modo autónomo |
| 1 | adelante (pulso) | 8 | modo manual |
| 2 | atrás (pulso) | 9 | balance de blancos |
| 3 | izquierda (pulso) | 10 | latido |
| 4 | derecha (pulso) | 11 | calibrar brújula |
| 5 | rumbo *n* | 12 | guardar color *n* |
| 6 | velocidad *n* | 13 | fijar rumbo *n* |
 
| Código | Estado | Código | Estado |
|---|---|---|---|
| 0 | DETENIDO | 8 | RETORNO |
| 1 | MANUAL_ADELANTE | 9 | SIN_ENLACE |
| 2 | MANUAL_ATRAS | 10 | BUSCAR_ATRAS |
| 3 | MANUAL_GIRO | 11 | BUSCAR_GIRO |
| 4 | BLOQUEADO | 12 | BUSCAR_AVANCE |
| 5 | SEGUIR_RUMBO | 13 | PERDIDO |
| 6 | EVADIR_GIRO | 14 | CALIBRANDO |
| 7 | EVADIR_AVANCE | | |
 
Colores: 0 desconocido · 1 negro · 2 blanco · 3 rojo · 4 amarillo · 5 verde · 6 azul.
 
### Lo que llega al PC
 
<img src="telemetria_maestro.png" width="520" alt="Líneas JSON que imprime el maestro">
```json
{"conectado": true, "modo": "manual", "estado": "DETENIDO", "rumbo_actual": 260.5,
 "rumbo_deseado": 261.0, "error_rumbo": 0.5, "distancia_cm": 247.3, "obstaculo": false,
 "color": "blanco", "rgb": [161, 153, 171], "velocidad": 60, "vel_izq": 0, "vel_der": 0,
 "evasiones": 0, "tiempo_s": 22.5, "rssi": -25, "fuente": "maestro"}
```
 
---
 
## 🧠 Funcionamiento del firmware del carro
 
Archivo: `micropython/1_CARRO_ESP32-S3_esclavo/main.py`. Arranca solo al encender.
 
### Lazo principal
 
```mermaid
flowchart TD
    A["Encender"] --> B["Buscar brújula en I²C<br/>cargar brujula.json y colores.json"]
    B --> C{"¿Hay colores.json?"}
    C -- No --> D["Balance de blancos<br/>(3 s sobre blanco)"]
    C -- Sí --> E
    D --> E["Lazo infinito"]
    E --> F["Revisar órdenes ESP-NOW"]
    F --> G["Revisar botón BOOT"]
    G --> H{"¿Pasaron 50 ms?"}
    H -- Sí --> I["Leer rumbo, distancia y color<br/>actualizar contadores"]
    I --> J{"Estado / modo"}
    J -- CALIBRANDO --> K["Paso de calibración"]
    J -- AUTÓNOMO --> L["control_autonomo()"]
    J -- MANUAL --> N["control_manual()"]
    K & L & N --> O{"¿Pasaron 100 ms?"}
    H -- No --> O
    O -- Sí --> P["Enviar telemetría"]
    O -- No --> E
    P --> E
```
 
El control corre a **20 Hz** y la telemetría a **10 Hz**. El diseño pedía al menos 5 Hz en la app (RNF-2).
 
### 1. Motores
 
```python
def motores(izq, der):
    izq, der = compensar(izq, der)            # mínimo para que arranquen
    if INTERCAMBIAR_LADOS: izq, der = der, izq  # motores cruzados en el L298N
    un_motor(pwm_izq, in1, in2, izq * AJUSTE_IZQ * (-1 if INVERTIR_IZQ else 1))
    un_motor(pwm_der, in3, in4, der * AJUSTE_DER * (-1 if INVERTIR_DER else 1))
```
 
`un_motor()` usa el signo para el sentido (IN = 1-0 o 0-1) y el valor absoluto para el ancho de pulso: `duty_u16 = abs(v) · 655` (0–65 500). Los ajustes `AJUSTE_IZQ/DER` compensan motores que giran a velocidades distintas.
 
### 2. Ultrasonido
 
Pulso de 10 µs por TRIG y medición del eco con `time_pulse_us` (tiempo máximo 25 ms):
 
$$d\,[\text{cm}] = \frac{t\,[\mu s] \cdot 0{,}0343}{2}$$
 
Sin eco → 400 cm; menos de 2 cm → lectura imposible (400 cm). El resultado es la **mediana de las 3 últimas** lecturas: un eco falso aislado no frena el carro, pero un obstáculo real, que aparece en todas, sí.
 
### 3. Brújula y su calibración
 
Si se gira el sensor una vuelta, los puntos $(x, y)$ medidos deberían formar un círculo centrado en el origen. En el carro, los imanes de los motores y el acero lo **desplazan** (hierro duro) y lo **ovalan**. Por eso, sin calibrar, el carro marcaba **248° apuntando al norte**:
 
<img src="brujula_sin_calibrar.png" width="560" alt="Brújula sin calibrar">
La calibración mide el círculo una vez y guarda en `brujula.json` el centro, la escala, la inversión y el norte:
 
$$o_x=\tfrac{x_{max}+x_{min}}{2},\quad r_x=\tfrac{x_{max}-x_{min}}{2},\quad s_x=\tfrac{\bar r}{r_x}\quad(\text{igual para } y)$$
 
$$\psi = \Big(\operatorname{atan2}\big(\pm(y-o_y)s_y,\;(x-o_x)s_x\big) - \psi_{norte} + \text{AJUSTE\_RUMBO}\Big) \bmod 360$$
 
- **Inversión (`inv`):** si al girar en sentido horario el ángulo baja, el sensor está boca abajo y se invierte $y$.
- **Calibración sin cable:** el carro gira solo en su sitio (45 %) hasta acumular unas 2 vueltas (≥ 760°) o 25 s. Después, el usuario escribe en la app el rumbo que marca la brújula del celular (**Fijar rumbo**) y el carro calcula $\psi_{norte}$.
El **error de rumbo** por el camino más corto es:
 
$$e = \big((\psi_d - \psi + 540) \bmod 360\big) - 180$$
 
### 4. Color
 
1. **Frecuencia por canal:** `f = 1 / (t_bajo + t_alto)` para rojo, verde y azul.
2. **Balance de blancos:** sobre blanco, esas frecuencias quedan como 255.
3. **Clasificación**, de dos formas:
**a) Por umbrales HSV** (si no hay calibración):
 
| Condición | Color |
|---|---|
| brillo $V < 0{,}22$ | negro |
| saturación $S < 0{,}22$ | blanco si $V > 0{,}6$; si no, negro |
| tono $H < 20°$ o $\ge 330°$ | rojo |
| $H < 75°$ | amarillo |
| $H < 170°$ | verde |
| $H < 270°$ | azul |
 
**b) Por colores aprendidos (recomendado):** desde la app se guarda el RGB de cada color de la pista real (`colores.json`). Cada lectura se compara con todos y gana el **más cercano**:
 
$$d_i = \sqrt{(R-R_i)^2 + (G-G_i)^2 + (B-B_i)^2}$$
 
Hay dos reglas de rechazo para los **bordes y las mezclas** entre colores:
 
- Si la menor distancia es mayor que `UMBRAL_DESCONOCIDO = 70`, la lectura es **desconocido**.
- Si gana *blanco*, pero por menos de `MARGEN_BLANCO = 25` frente a un color de la pista, también es **desconocido**: no es un blanco seguro.
El diseño del Corte 2 proponía lo mismo con cromaticidad $r=R/C$ y un umbral de 0,08. Aquí se hace con RGB normalizado porque el TCS3200 no entrega el canal C.
 
### 5. Modo manual por pulsos
 
```mermaid
stateDiagram-v2
    [*] --> DETENIDO
    DETENIDO --> MANUAL_ADELANTE: flecha arriba o voz avanza, 0,5 s
    DETENIDO --> MANUAL_ATRAS: flecha abajo o voz retrocede, 0,5 s
    DETENIDO --> MANUAL_GIRO: flechas izquierda o derecha, 0,25 s
    MANUAL_ADELANTE --> DETENIDO: termina el pulso
    MANUAL_ATRAS --> DETENIDO: termina el pulso
    MANUAL_GIRO --> DETENIDO: termina el pulso
    MANUAL_ADELANTE --> BLOQUEADO: obstáculo a menos de 15 cm
    DETENIDO --> SIN_ENLACE: sin latido 2 s (en movimiento)
```
 
Cada toque **alarga** el pulso, así que para recorrer más distancia se oprime varias veces. La orden `rumbo N` gira en su sitio hasta el ángulo pedido, con velocidad proporcional al error.
 
### 6. Modo autónomo
 
```mermaid
stateDiagram-v2
    direction LR
    [*] --> SEGUIR_RUMBO: botón Autónomo o BOOT
    SEGUIR_RUMBO --> EVADIR_GIRO: obstáculo a menos de 25 cm
    EVADIR_GIRO --> EVADIR_AVANCE: llegó a ψ + 55°
    EVADIR_AVANCE --> EVADIR_GIRO: aún hay obstáculo (+30°)
    EVADIR_AVANCE --> RETORNO: 1,3 s
    RETORNO --> SEGUIR_RUMBO: rumbo recuperado o ve color
    SEGUIR_RUMBO --> BUSCAR_ATRAS: 1,5 s en blanco (perdido)
    SEGUIR_RUMBO --> BUSCAR_GIRO: 2,5 s en color desconocido
    BUSCAR_ATRAS --> SEGUIR_RUMBO: deshizo el camino y volvió a ver color
    BUSCAR_ATRAS --> BUSCAR_GIRO: sin memoria
    BUSCAR_GIRO --> SEGUIR_RUMBO: encontró color
    BUSCAR_GIRO --> BUSCAR_AVANCE: barrido completo sin color
    BUSCAR_AVANCE --> BUSCAR_GIRO: avanza 0,4 s
    BUSCAR_GIRO --> PERDIDO: 3 barridos sin color
    PERDIDO --> SEGUIR_RUMBO: vuelve a ver color
```
 
#### 6.1 Seguidor de borde progresivo
 
El carro tiene **un solo sensor de color**, así que no puede seguir el centro de la franja: sigue su **borde**. Sobre color se abre hacia el blanco, y sobre blanco gira hacia la franja. La corrección **crece con el tiempo** que lleva del mismo lado:
 
| Tiempo en el mismo lado | Llanta exterior | Llanta interior | Efecto |
|---|---|---|---|
| < 150 ms (`T_SUAVE_MS`) | $v$ | $0{,}55\,v$ | Corrección suave |
| 150–400 ms (`T_FUERTE_MS`) | $0{,}85\,v$ | $0{,}085\,v$ | Corrección fuerte |
| > 400 ms | $+0{,}85\,v$ | $-0{,}85\,v$ | Gira en su sitio (curva cerrada) |
| > 1,5 s en blanco | — | — | Perdido → recuperación |
 
Así, en una curva cerrada que se dobla **hacia el lado de la franja**, el carro corrige cada vez más fuerte y no la atraviesa. Antes la cruzaba completa y salía por el otro borde. `LADO_PISTA = +1` sigue el borde izquierdo (la franja queda a la derecha); `−1`, el derecho.
 
#### 6.2 Cambio de color y mezclas
 
En el paso de rojo a verde el sensor ve una mezcla. Esa lectura queda como **desconocido**, que **no cuenta como blanco**: el carro la trata como pista y sigue. Si lleva más de 2,5 s sin reconocer nada, hace una búsqueda corta (`BARRIDO_CERCA`).
 
#### 6.3 Recuperación: retroceder por el mismo camino
 
Mientras está fuera de la franja, el carro **guarda cada orden de motores** (hasta 5 s). Si se pierde:
 
1. Ejecuta esas órdenes **al revés y en orden inverso**, así vuelve exactamente por donde vino.
2. Al ver color, avanza 150 ms más y retoma el seguimiento **por el otro borde**: si girando hacia un lado no encontró la franja, estaba del otro.
3. Si no tenía memoria, hace el barrido: gira 0,2 s, 0,4 s, 0,6 s… alternando de lado y empezando por el lado donde encontró la pista la última vez.
#### 6.4 Evasión de obstáculos
 
Usa la brújula:
1. Gira hasta $\psi + 55°$.
2. Avanza 1,3 s.
3. Vuelve al rumbo original con el control proporcional ($K_p = 1{,}2$).
$$v_{izq} = v_0 + K_p\,e,\qquad v_{der} = v_0 - K_p\,e,\qquad v_0 = 0{,}35\,v \text{ si } |e|>45°$$
 
Si durante el avance todavía hay algo a menos de 15 cm, gira 30° más. Si al volver encuentra color, retoma la pista de inmediato.
 
### 7. Calibración sin cable (por ESP-NOW)
 
| Orden | Qué hace el carro | Se guarda en |
|---|---|---|
| `calibrar_brujula` | Gira solo ~2 vueltas, calcula centro, escala e inversión | `brujula.json` |
| `fijar_rumbo N` | Calcula el norte para que el rumbo actual sea N° | `brujula.json` |
| `calibrar_color N` | Promedia 10 lecturas y guarda el RGB del color N (el blanco primero, porque es la referencia) | `colores.json` |
| `calibrar_blanco` | Balance de blancos rápido (3 s) | memoria |
 
Los archivos quedan en la flash de la S3 y no se borran al subir un `main.py` nuevo.
 
---
 
## 🔌 Funcionamiento del firmware del maestro
 
Archivo: `micropython/2_MAESTRO_ESP32/main.py`.
 
```mermaid
flowchart LR
    A["ESP-NOW: telemetría<br/>(29 bytes)"] --> B["struct.unpack<br/>+ nombres de estado y color"] --> C["print(JSON) por USB<br/>LED parpadea"]
    D["USB: rumbo 90"] --> E["Texto → código de acción"] --> F["Empaqueta 7 bytes<br/>y envía 3 veces"]
    G["Cada 500 ms"] --> H["Latido"]
    I["1,5 s sin datos"] --> J["imprime conectado: false"]
```
 
Lee el USB **carácter por carácter** con `select.poll`, así nunca se bloquea. Se puede probar sin la app: desde `mpremote connect COM3 repl` se escribe `adelante` y Enter.
 
---
 
## 🖥️ Aplicación en Streamlit y asistente IRIS
 
<img src="dashboard_iris.png" width="820" alt="Dashboard I.R.I.S.">
### Diseño de la interfaz
 
| Zona | Contenido |
|---|---|
| **Barra lateral** | Puerto del maestro, señal ESP-NOW (dBm), balance de blancos, **🧭 Calibrar sin cable** (brújula, fijar rumbo, guardar colores), IRIS en voz alta |
| **Columna 1 · Control** | Modo manual/autónomo, velocidad, flechas por pulsos, rumbo deseado |
| **Columna 2 · En vivo** | Estado, **brújula polar** (actual en azul, deseado en naranja), rumbo, error, distancia, evasiones, recuadro del color con su RGB, velocidad de cada motor, gráfica de rumbo en el tiempo, variables en JSON |
| **Columna 3 · IRIS** | Círculo de voz, historial de conversación y respaldo para grabar o escribir |
 
La columna en vivo usa `@st.fragment(run_every=0.3)`: solo esa parte se refresca cada 0,3 s, sin recargar la página. La conexión serie se abre una sola vez con `@st.cache_resource` y la comparten todas las pestañas (PC y celular).
 
| Corte 2 · app probada con el simulador por Wi-Fi | Robot construido · dashboard I.R.I.S. |
|---|---|
| <img src="app_simulador_corte2.png" width="400"> | <img src="dashboard_iris.png" width="400"> |
 
Comparación con el Corte 2: allí la app pedía `/estado` por HTTP a 5 Hz a una IP. Ahora lee el JSON que imprime el maestro por USB, y en la barra lateral se elige el **puerto COM**, no una IP.
 
### Ciclo de conversación de IRIS
 
```mermaid
flowchart LR
    A["Tocar el círculo<br/>(una vez)"] --> B["🎙️ Escuchando<br/>SpeechRecognition es-CO"]
    B -- "frase" --> C["🧠 Pensando<br/>app.py + motor de reglas"]
    C -- "orden" --> D["Maestro → carro"]
    C -- "respuesta" --> E["🔊 Hablando<br/>speechSynthesis<br/>(micrófono en pausa)"]
    E --> B
```
 
- **Componente propio** (`componentes/asistente_voz/index.html`): HTML y JavaScript sin librerías, con el reconocimiento y la síntesis de voz del navegador (Chrome o Edge).
- **Escucha continua:** Chrome apaga el micrófono tras un silencio; el componente lo reenciende solo.
- **No se escucha a sí misma:** mientras habla, el micrófono queda en pausa.
- **Nombre opcional:** con la casilla *Solo responder si digo "IRIS"*, ignora lo que no lleve el nombre. Tras cada respuesta deja 8 s para seguir hablando sin repetirlo.
- **Filtro de tema:** solo responde preguntas del carro; lo demás lo rechaza.
- **Órdenes:** *"avanza"*, *"detente"*, *"modo autónomo"*, *"rumbo 90"*, *"velocidad 50"*.
- **Preguntas con datos en vivo:** *"¿qué color ves?"*, *"¿a cuánto está el obstáculo?"*.
- **Celular:** `iniciar_celular.py` crea un certificado y abre la app por **https**, porque el navegador del celular solo deja usar el micrófono en páginas seguras.
---
 
## 🏁 Práctica en la pista #2
 
### Las tres pistas del curso
 
| Nivel | Obstáculos (mín.) | Colores | Simulación (PyBullet) | Prueba física |
|---|---|---|---|---|
| 1 · Ovalada | 4 | 3 | ✅ | — |
| **2 · Estrella** | **6** | **4** | ✅ | ✅ **Realizada** |
| 3 · Irregular | 8 | 6 | ✅ | — |
 
| Pista 1 (simulada) | Pista 2 (simulada) | Pista 3 (simulada) |
|---|---|---|
| <img src="pybullet_pista1.jpg" width="260"> | <img src="pybullet_pista2.jpg" width="260"> | <img src="pybullet_pista3.jpg" width="260"> |
 
### Pista #2 real
 
| Pista construida | Robot en la pista |
|---|---|
| <img src="pista2_real.jpg" width="330"> | <img src="carro_real_pista2.jpg" width="420"> |
 
Circuito **cerrado en forma de estrella**, pintado sobre papel blanco, con franjas anchas de **amarillo, rojo, verde y azul** y curvas en S cerradas. El blanco es "fuera de la pista".
 
### Procedimiento
 
1. Calibrar desde la app, sin cable: brújula y rumbo, y luego **blanco → amarillo → rojo → verde → azul**, con el sensor en el centro de cada franja.
2. Comprobar en manual que el recuadro de color coincide con cada franja y que ⬅️ ➡️ giran hacia el lado correcto.
3. Poner el sensor sobre el **borde izquierdo** de una franja, mirando hacia donde sigue el circuito, y activar **Autónomo** (o pulsar BOOT).
4. Colocar los obstáculos en tramos rectos.
### Qué se evaluó
 
| Prueba | Qué se observa en la app |
|---|---|
| Lectura de los 4 colores y el blanco | Recuadro de color y RGB |
| Cruce entre colores | Aparece *DESCONOCIDO* un instante y el estado sigue en SEGUIR_RUMBO |
| Curvas en S | Estado SEGUIR_RUMBO, motores alternando corrección |
| Salida de la franja | BUSCAR_ATRAS → SEGUIR_RUMBO |
| Obstáculo | EVADIR_GIRO → EVADIR_AVANCE → RETORNO y contador de evasiones |
| Manual por pulsos y voz | MANUAL_* → DETENIDO tras cada toque u orden |
 
🎥 **Video del funcionamiento:** [ver en Google Drive](https://drive.google.com/file/d/1xEne_KOh2mfeR-sLCUqiGfK998vWz19C/view?usp=sharing) (también en [Anexos](#-anexos)).
 
📝 *Completar con los resultados medidos: vueltas completas, tiempo por vuelta y obstáculos esquivados de 6.*
 
---
 
## 🛠️ Problemas encontrados y soluciones
 
| # | Síntoma | Causa | Solución |
|---|---|---|---|
| 1 | `esptool` no encontraba el firmware | Se descargó el `.uf2` y no el `.bin` | Usar `ESP32_GENERIC_S3-…-v1.29.0.bin` (dirección `0`) y `ESP32_GENERIC-…bin` (dirección `0x1000`) |
| 2 | `invalid header: 0xffffffff` en la S3 | Flash borrada sin firmware | Volver a escribir el `.bin` con `write-flash` |
| 3 | `could not enter raw repl` | La placa está corriendo y el maestro imprime sin parar | Detener con Ctrl + C antes de subir; se automatizó en **`subir.py`** |
| 4 | `failed to access COMx` | Streamlit, Thonny o un `repl` tenía el puerto, o Windows le cambió el número | Cerrar procesos y revisar con `mpremote connect list` |
| 5 | La llanta derecha no giraba | Falla del canal B (OUT3/OUT4) | Diagnóstico con `prueba_motor_derecho.py` (pines, ENB sin PWM y con PWM) |
| 6 | Los giros salían al revés | Motores cruzados en el L298N | `INTERCAMBIAR_LADOS = True` |
| 7 | Una llanta giraba más rápido | Diferencia entre motores TT | `AJUSTE_IZQ` / `AJUSTE_DER` |
| 8 | Brújula en 248° apuntando al norte | Campo de los motores (hierro duro) y sin calibrar | Calibración de centro, escala, inversión y norte, también sin cable |
| 9 | Quedaba BLOQUEADO sin obstáculo | Ecos falsos del HC-SR04 | Mediana de 3 y descarte de lecturas < 2 cm |
| 10 | Confundía blanco con rojo | Umbrales HSV fijos y luz del lugar | Calibrar cada color en la pista real y usar vecino más cercano |
| 11 | Se perdía al cambiar de color | La mezcla se leía como blanco | Clase *desconocido* con umbral y margen frente al blanco |
| 12 | Se quedaba quieto en las curvas | Potencia baja tras la caída del L298N | `VEL_MIN = 40` y `VEL_GIRO_MIN = 65` |
| 13 | Atravesaba la franja en curvas cerradas | Corrección de fuerza fija | Seguidor **progresivo** (suave → fuerte → giro en su sitio) |
| 14 | Se iba hacia el blanco y no volvía | Barrido por tiempo poco dirigido | **Retroceso por el mismo camino** y cambio de borde |
| 15 | Sin datos al quitar el USB | La S3 quedaba sin alimentación | 5 V desde la batería al pin 5V/VIN y GND común |
 
---
 
## 📂 Estructura del repositorio
 
```
CARRO_JARVIS/
├── micropython/
│   ├── 1_CARRO_ESP32-S3_esclavo/main.py   # firmware del carro (ESP32-S3)
│   ├── 2_MAESTRO_ESP32/main.py            # firmware del maestro (puente USB ↔ ESP-NOW)
│   └── 3_PRUEBAS_SENSORES_S3/             # pruebas de brújula, color, motores y ultrasonido
├── calibrar_brujula.py                    # calibración por cable (alternativa a la de la app)
├── calibrar_colores.py                    # calibración de colores por cable
├── prueba_avance.py                       # prueba de cada motor por separado
├── prueba_motor_derecho.py                # diagnóstico completo del canal B del L298N
├── subir.py                               # sube un main.py aunque la placa esté ocupada
├── 4_DASHBOARD_Y_JARVIS_python/
│   ├── app.py                             # dashboard Streamlit + IRIS
│   ├── componentes/asistente_voz/index.html
│   ├── carro/                             # config, conexión serie, chatbot, lógica
│   ├── iniciar_celular.py                 # https para usar el micrófono en el celular
│   ├── tests/                             # pruebas con pytest
│   └── requirements.txt
└── *.png / *.jpg                         # imágenes de este README (en la raíz)
```
 
---
 
## 🚀 Instalación y uso
 
### 1. MicroPython en las placas (una sola vez)
 
Descargar de micropython.org la versión **v1.29.0** en formato **`.bin`**:
 
```powershell
python -m pip install esptool mpremote
# Carro: ESP32-S3 (dirección 0)
python -m esptool --chip esp32s3 --port COM7 erase-flash
python -m esptool --chip esp32s3 --port COM7 --baud 460800 write-flash -z 0 ESP32_GENERIC_S3-20260824-v1.29.0.bin
# Maestro: ESP32 (dirección 0x1000)
python -m esptool --chip esp32 --port COM3 erase-flash
python -m esptool --chip esp32 --port COM3 --baud 460800 write-flash -z 0x1000 ESP32_GENERIC-20260824-v1.29.0.bin
```
 
### 2. Subir los programas
 
Con el dashboard y Thonny cerrados, y el carro apagado:
 
```powershell
python subir.py COM7 .\micropython\1_CARRO_ESP32-S3_esclavo\main.py
python subir.py COM3 .\micropython\2_MAESTRO_ESP32\main.py
```
 
`subir.py` manda Ctrl + C hasta que aparece `>>>`, sube el archivo con `mpremote` y reinicia la placa. Si algo falla, lo reintenta hasta 5 veces.
 
### 3. Abrir la app
 
```powershell
cd 4_DASHBOARD_Y_JARVIS_python
python -m pip install -r requirements.txt
python -m streamlit run app.py          # o: python iniciar_celular.py (micrófono en el celular)
```
 
Desconectar el USB del carro y encenderlo con la batería. En la barra lateral elegir el puerto del **maestro**.
 
### 4. Calibrar (desde la app, sin cable)
 
1. **🧭 Calibrar brújula**: el carro gira solo.
2. **Fijar rumbo**: escribir el valor que marca la brújula del celular.
3. **Colores**: blanco primero y luego cada color de la pista, con el sensor en el centro de la franja.
---
 
## 🎛️ Parámetros ajustables
 
Todos están al inicio de `1_CARRO_ESP32-S3_esclavo/main.py`.
 
| Parámetro | Valor | Si pasa esto… |
|---|---|---|
| `INTERCAMBIAR_LADOS` | `True` | Los giros salen al revés → cambiarlo |
| `INVERTIR_IZQ` / `INVERTIR_DER` | `False` | Un lado va hacia atrás al avanzar → `True` en ese lado |
| `AJUSTE_IZQ` / `AJUSTE_DER` | `1.0` | Se desvía al avanzar → bajar el del lado rápido de 0,05 en 0,05 |
| `VEL_MIN` / `VEL_GIRO_MIN` | `40` / `65` | Se queda quieto en las curvas → subirlos |
| `LADO_PISTA` | `1` | Se sale hacia afuera → `-1` y arrancar por el borde derecho |
| `T_SUAVE_MS` / `T_FUERTE_MS` | `150` / `400` | Zigzaguea mucho → subir `T_SUAVE_MS` |
| `T_PERDIDO_MS` | `1500` | Retrocede demasiado pronto → subirlo |
| `UMBRAL_DESCONOCIDO` / `MARGEN_BLANCO` | `70` / `25` | Marca DESCONOCIDO sobre la pista → subir el umbral |
| `DIST_OBSTACULO` | `25` cm | Esquiva tarde → subirlo |
| `ANG_EVASION` / `T_AVANCE_MS` | `55°` / `1300` ms | Choca con el obstáculo al rodearlo → subirlos |
| `T_PULSO_MS` / `T_PULSO_GIRO_MS` | `500` / `250` | Pulsos manuales más largos o más cortos |
| `AJUSTE_RUMBO` | `0` | Todas las lecturas corridas lo mismo → (real − medido) |
| `GRUPO` / `CANAL` | `7` / `1` | Deben ser **iguales** en carro y maestro |
 
---
 
## 🔭 Limitaciones y trabajo futuro
 
- **Etapa de potencia:** volver al **TB6612FNG** con buck independiente, como en el diseño. Bajaría la caída de voltaje y permitiría velocidades más bajas sin la compensación de `VEL_MIN`.
- **Sensor de color:** el **TCS34725** con filtro IR y canal C es menos sensible a la luz ambiente.
- **Medición de batería** por ADC con divisor, y aviso en la app cuando esté baja.
- **Evasión sin brújula:** la maniobra actual depende de una brújula bien calibrada. Una maniobra por tiempo o con encoders sería más robusta cerca de los motores.
- **Segundo sensor de color** o un arreglo de sensores infrarrojos, para seguir el centro de la franja en lugar del borde.
- **Pistas #1 y #3 en físico**, que por ahora solo se validaron en simulación.
---
 
## 📚 Referencias
 
1. Espressif Systems, *ESP32-S3 Series Datasheet* y *ESP-NOW User Guide*.
2. ElecFreaks, *HC-SR04 Ultrasonic Ranging Module User Guide*.
3. TAOS / ams-OSRAM, *TCS3200 Programmable Color Light-to-Frequency Converter* y *TCS3472 Datasheet*.
4. QST, *QMC5883L 3-Axis Magnetic Sensor Datasheet*; Honeywell, *HMC5883L Datasheet*.
5. STMicroelectronics, *L298 Dual Full-Bridge Driver Datasheet*; Toshiba, *TB6612FNG Datasheet*.
6. R. Siegwart, I. Nourbakhsh y D. Scaramuzza, *Introduction to Autonomous Mobile Robots*, 2.ª ed., MIT Press, 2011.
7. MicroPython, documentación de `machine`, `espnow` y `mpremote`. https://docs.micropython.org
8. Streamlit Inc., *Streamlit Documentation*. https://docs.streamlit.io
9. A. S. Aguirre y A. E. Maldonado, *Primer entregable del proyecto final: arquitectura, diseño y construcción de un robot móvil basado en ESP32*, UMNG, 2026-2.
---
 
## 📎 Anexos
 
### Anexo A · Video del funcionamiento en la pista #2
 
<div align="center">
[![Ver video del funcionamiento](https://img.shields.io/badge/Ver%20video-Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1xEne_KOh2mfeR-sLCUqiGfK998vWz19C/view?usp=sharing)
 
<a href="https://drive.google.com/file/d/1xEne_KOh2mfeR-sLCUqiGfK998vWz19C/view?usp=sharing"><img src="carro_real_pista2.jpg" width="420" alt="Video del robot en la pista #2"></a>
 
*Haz clic en la imagen o en el botón para ver el video del robot recorriendo la pista #2.*
 
</div>
El video muestra:
- El arranque del modo autónomo desde la app de Streamlit por enlace ESP-NOW, sin cable USB en el carro.
- El seguimiento de las franjas de color y el cruce entre colores.
- La recuperación cuando el sensor cae en blanco.
- El control manual por pulsos y la interacción por voz con IRIS.
Enlace directo: https://drive.google.com/file/d/1xEne_KOh2mfeR-sLCUqiGfK998vWz19C/view?usp=sharing
 
### Anexo B · Imágenes del proyecto
 
| Archivo | Contenido |
|---|---|
| `carro_real_pista2.jpg` | Robot construido sobre la pista #2 |
| `carro_vista_superior.jpg`, `carro_vista_frontal.jpg` | Estructura real del robot |
| `cad_real_frontal.png`, `cad_real_trasera.png`, `cad_real_lateral.png`, `cad_real_nivel_inferior.png` | Modelo CAD del robot construido |
| `plano_real_base_inferior.png`, `plano_real_base_superior.png` | Planos del robot construido |
| `pista2_real.jpg` | Pista #2 usada en la práctica |
| `dashboard_iris.png` | Dashboard de Streamlit con el asistente IRIS |
| `telemetria_maestro.png` | Telemetría recibida por el maestro |
| `brujula_sin_calibrar.png` | Lectura de la brújula antes de calibrar |
| `esquema_electrico_diseno.png` | Esquema eléctrico del diseño |
| `cad_frontal.png`, `cad_trasera.png` | Modelo CAD del diseño (Corte 2) |
| `plano1_base_inferior.png`, `plano2_base_superior.png`, `plano3_lateral.png` | Planos de fabricación |
| `app_simulador_corte2.png` | App del simulador del Corte 2 |
| `pybullet_pista1.jpg`, `pybullet_pista2.jpg`, `pybullet_pista3.jpg` | Simulación en PyBullet de las 3 pistas |
 
---
 
<div align="center">
**Universidad Militar Nueva Granada · Ingeniería Mecatrónica · 2026-2**
 
</div>
 
