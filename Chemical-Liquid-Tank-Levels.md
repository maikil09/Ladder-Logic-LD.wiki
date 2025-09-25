Este trabajo se centra en un sistema que automatiza el control de niveles en un tanque químico usando sensores de nivel (vacío, mínimo, alto) conectados a un PLC que ejecuta toda la lógica necesaria que lee a nuestros sensores y enciende los actuadores necesarios, con él objetivo de informar al usuario en que nivel se encuentra el tanque y informar si se encontró algún error en la lectura de los sensores. La HMI en CODESYS muestra el estado del tanque de acuerdo al estado en el que se encuentren los sensores.

Para este trabajo se simularon los sensores con un DIP Switch en el que cada una de las entradas representa un sensor y para simular la PLC se uso un Arduino UNO.

El control automático de niveles en tanques es muy importante en la industria porque ayuda a garantizar que los procesos sean seguros y eficientes. Con este tipo de sistemas se evita que los tanques se desborden o se queden vacíos, lo que podría causar pérdidas de producto, riesgos para los trabajadores y daños en los equipos. Además, permite ahorrar energía y reducir el desgaste de las bombas al encenderse solo cuando es necesario, manteniendo la producción más estable y confiable. También facilita que las empresas cumplan con normas de seguridad y calidad, al mismo tiempo que hace más fácil detectar y resolver fallas sin detener toda la operación.

## Entradas y Salidas 

**Entradas(Sensores):**  
Las entradas están definidas para recibir una señal digital es decir 1(Activo) y 0(No Activo)

- **B1** = Es el sensor que indica que el nivel del tanque es bajo
- **B2** = Es el sensor que indica que el nivel del tanque es medio
- **B3** = Es el sensor que indica que el nivel del taque es alto

**Salidas(Actuadores):**  
Al igual que las entradas, las salidas también son digitales es decir 1(Activo) y 0(No Activo) y en esta simulación están representadas por los bombillos led, uno por cada una de las posibles salidas.

- **H1** = Esta salida activa(1) significa que el nivel del tanque es **Correcto**
- **H2** = Esta salida activa(1) significa que el nivel del tanque es **Muy Bajo**
- **H3** = Esta salida activa(1) significa que el nivel del tanque es **Muy Alto**
- **H4** = Esta salida activa(1) significa que el tanque esta **Vacío**
- **H5** = Esta salida activa(1) significa que hubo un **error** en alguno de los sensores.

 
## Implementación y Diseño

para el desarrollo de este trabajo se realizo lo siguiente:

### Tabla de Verdad
El objetivo de construir las tablas de verdad es definir para cada combinación de los tres sensores (B1, B2, B3), qué bombillo debe encenderse (H1–H5) para indicar el estado del tanque (vacío, muy bajo, correcto, muy alto) y detectar combinaciones inválidas como “Error”. En otras palabras es el mapa que nos traduce las entradas y salidas y nos da las bases para continuar con el trabajo.

<p align="center">
    <img width="843" height="227" alt="image" src="https://github.com/user-attachments/assets/8d1e3846-b357-4c45-b1fd-097fb8536e3b" />
</p>


### Circuito Lógico 

Una ves se realizo la tabla de verdad se procedió a diseñar el respectivo circuito lógico que es otra pieza fundamental para el desarrollo de la logica ladder tanto en **Codesys** como en **Open PLC**

El circuito como ya lo vimos cuenta con 3 entradas y 5 salidas, donde la lógica para encender cada una mayormente es usando compuertas **AND** y **NOT** y para encender la salida de los errores si es necesario una compuerta **OR** ya que aquí debemos tener en cuenta que si el sensor de nivel alto esta encendido pero el de nivel bajo no es que hay algo mal y lo mismo pasa con el de nivel correcto.

<p align="center">
<img width="1024" height="792" alt="image" src="https://github.com/user-attachments/assets/c3862560-fc89-4fad-a140-7113877a2abc" />
</p>


### Diagrama Ladder

El diagrama Ladder es la forma en la que llevamos al programa la lógica que definimos con la tabla de verdad y el circuito. Se parece a un plano eléctrico con líneas y contactos, lo que lo hace fácil de leer y entender. En este caso nos permite mostrar de manera clara cuándo se debe encender cada bombillo según el estado de los sensores del tanque. De esta forma, todo lo que antes estaba en papel pasa a ser una programación que el PLC puede ejecutar y que podemos simular en CODESYS y en OpenPLC.

Vamos ver como se comportan las salidas en el diagrama ladder al variar cada una de las entradas:

#### Diagrama Ladder para la salida H1 **(Nivel Correcto)**

Se enciende cuando B1 y B2 están activos y B3 está apagado (B1=1, B2=1, B3=0).

<p align="center">
<img width="640" height="289" alt="image" src="https://github.com/user-attachments/assets/9a6d7889-1a8a-4398-a777-eae9ef944b1a" />
</p>

#### Diagrama Ladder para la salida H2 **(Nivel Muy Bajo)**
Se enciende cuando solo el sensor de abajo (B1) está activo y los otros dos no (B1=1, B2=0, B3=0).

<p align="center">
<img width="611" height="266" alt="image" src="https://github.com/user-attachments/assets/c3fc2c13-3e6c-411c-9458-7fa993b6cba3" />
</p>

#### Diagrama Ladder para la salida H3 **(Nivel Muy Alto)*
Se enciende cuando los tres sensores están activos (B1=1, B2=1, B3=1).

<p align="center">
<img width="613" height="275" alt="image" src="https://github.com/user-attachments/assets/41e5032a-1a4e-4933-922f-43b3ce3fc0b7" />
</p>

#### Diagrama Ladder para la salida H4 **(Vacío)**
Se enciende cuando ningún sensor marca nivel (B1=0, B2=0, B3=0).

<p align="center">
<img width="581" height="259" alt="image" src="https://github.com/user-attachments/assets/8d778248-1ee4-4bf6-b36b-96b69d2e71cf" />
</p>

#### Diagrama Ladder para la salida H5 **(Error)**
Se enciende cuando aparece una combinación imposible como:
- B2=1 pero B1=0,
- B3=1 con B2=0,
- B3=1 con B1=0

<p align="center">
<img width="584" height="271" alt="image" src="https://github.com/user-attachments/assets/5d9f11c0-4a6e-47b2-a467-5a64cbb277f9" />
</p>

### Diseño del HMI (Human-Machine Interface)

El HMI fue diseñado para mostrar de manera sencilla el estado del tanque a través de bombillos indicadores de colores. Cada bombillo corresponde a una condición específica: Vacío (blanco), Muy Bajo (azul), Correcto (verde), Muy Alto (amarillo) y Error (rojo). De esta forma, el usuario puede identificar rápidamente en qué nivel se encuentra el tanque o si existe alguna falla en los sensores. Además, se usaron botones que representan los sensores simulados con un DIP switch, lo que facilita la interacción y comprobación del sistema en tiempo real.

#### Diseño del HMI cuando el tanque esta **vacío**

<p align="center">
<img width="684" height="502" alt="image" src="https://github.com/user-attachments/assets/7f42869c-6165-4c79-9e20-e91d0713b2b9" />
</p>

#### Diseño del HMI cuando el tanque esta en nivel **Muy Bajo**

<p align="center">
<img width="673" height="512" alt="image" src="https://github.com/user-attachments/assets/cac63019-5a46-4f29-82d6-714d7b4b5e3e" />
</p>

#### Diseño del HMI cuando el tanque esta en nivel **Correcto**

<p align="center">
<img width="610" height="503" alt="image" src="https://github.com/user-attachments/assets/3c033173-51c7-462f-aeb7-303dbc27b7bb" />
</p>

#### Diseño del HMI cuando el tanque esta en nivel **Muy Alto**

<p align="center">
<img width="636" height="511" alt="image" src="https://github.com/user-attachments/assets/bb46ebdb-b4eb-457c-b1d8-b2417eb15742" />
</p>

#### Diseño del HMI cuando el tanque esta en nivel **Error**

En este sistema, el indicador Error (H5) se enciende cuando la lectura de los sensores no corresponde a una situación real del tanque; es decir, cuando aparece una combinación imposible. Por ejemplo, que el sensor alto (B3) marque “encendido” mientras el medio (B2) o el bajo (B1) están “apagados”, o que B2 esté encendido y B1 apagado.

<p align="center">
<img width="690" height="514" alt="image" src="https://github.com/user-attachments/assets/926b90c8-09a4-49fc-8d8a-cc99126ebae9" />
</p>

<p align="center">
<img width="642" height="493" alt="image" src="https://github.com/user-attachments/assets/ecb78b92-acab-4d3a-a1ba-e790f721c2b2" />
</p>

#### Manejo de la animación para que el agua se acumule
Para el manejo del agua en **codesys** se implemento un poco mas de lógica en el diagrama Ladder para el manejo de colores en la HMI mas específicamente para los rectángulos que simulan en algua. Allí se definieron salidas auxiliares (.ColorVacio, .ColorBajo, .ColorCorrecto) que encienden los indicadores gráficos en la interfaz y lograr que el agua se acumulara y lograr el efecto de que cuando active o desactive los sensores en orden el vaso parezca que se esta llenando y se logre una mejor compresión del funcionamiento.

<p align="center">
<img width="722" height="495" alt="image" src="https://github.com/user-attachments/assets/295ee263-ed1e-43a4-b580-afbe8a5abc0a" />
</p>


## Implementación física con Arduino y OpenPLC

### Materiales

- 1 Arduino UNO
- 1 DIP switch de 6 posiciones donde use solo las primeras tres posiciones para simular B1, B2 y B3 
- 5 LEDs para los actuadores H4/H2/H1/H3/H5
- 5 Resistencias 220 Ω para los leds
- Protoboard y Jumpers macho–macho

### Lógica definida en Open PLC
En OpenPLC definimos las variables BOOL y las direcciones IEC. Las entradas/salidas quedaron de la siguiente manera:

<p align="center">
<img width="854" height="214" alt="image" src="https://github.com/user-attachments/assets/367ec7a3-48f9-4c73-9e54-b6ec64700ed9" />
</p>


### Mapa de pines 

OpenPLC expone las entradas y salidas del **Arduino UNO** con direcciones IEC.  
- Las **entradas digitales** van de `%IX0.0` a `%IX0.4` en los pines **D2–D6**.  
- Las **salidas digitales** van de `%QX0.0` a `%QX0.3` en los pines **D7, D8, D12 y D13**.  
- Las **entradas analógicas** A0–A5 se leen como `%IW0.0`–`%IW0.5`.  
- Las **salidas analógicas/PWM** están en **D9–D11** como `%QW0.0`–`%QW0.2`.  

Con este mape pude programar las entradas para pasar el código de OPEN PLC al arduino


#### Mapa oficial

| Grupo             | Pin Arduino | OpenPLC I/O |
|-------------------|:-----------:|-------------|
| **Digital Inputs**  | D2  | `%IX0.0` |
|                   | D3  | `%IX0.1` |
|                   | D4  | `%IX0.2` |
|                   | D5  | `%IX0.3` |
|                   | D6  | `%IX0.4` |
| **Digital Outputs** | D7  | `%QX0.0` |
|                   | D8  | `%QX0.1` |
|                   | D12 | `%QX0.2` |
|                   | D13 | `%QX0.3` |
| **Analog Inputs**   | A0  | `%IW0.0` |
|                   | A1  | `%IW0.1` |
|                   | A2  | `%IW0.2` |
|                   | A3  | `%IW0.3` |
|                   | A4  | `%IW0.4` |
|                   | A5  | `%IW0.5` |
| **Analog Outputs**  | D9  | `%QW0.0` |
|                   | D10 | `%QW0.1` |
|                   | D11 | `%QW0.2` |

> **Referencia de la Tabla:** [OpenPLC Project – Arduino Pin Mapping](https://openplcproject.github.io/runtime/arduino/)

### Montaje Físico

Este montaje permitió validar de manera práctica la lógica desarrollada en OpenPLC, comprobando que cada combinación de los interruptores encendiera el LED correspondiente según la tabla de verdad y el diagrama Ladder.
<p align="center">
<img width="478" height="850" alt="image" src="https://github.com/user-attachments/assets/bbd8cc0f-f0e0-4b52-83fb-3895375c54d8" />
</p>

## Video Explicativo

El video se encuentra cargado en youtube en el siguiente enlace:

[![Ver el video en YouTube](https://img.youtube.com/vi/YjbO-taO3S0/hqdefault.jpg)](https://www.youtube.com/watch?v=YjbO-taO3S0)

## Referencias

- OpenPLC Project. *Runtime para Arduino*. Disponible en: [https://openplcproject.github.io/runtime/arduino/](https://openplcproject.github.io/runtime/arduino/)  

- SolisPLC. *Ladder Logic Tutorial for PLC Programmers*. Disponible en: [https://www.solisplc.com/tutorials/ladder-logic-tutorial-for-plc-programmers](https://www.solisplc.com/tutorials/ladder-logic-tutorial-for-plc-programmers)  

- InfoPLC. *Introducción a la programación en CODESYS*. Disponible en: [https://www.infoplc.net/descargas/codesys/introduccion-programacion-codesys#:~:text=CoDeSys%20es%20una%20herramienta...](https://www.infoplc.net/descargas/codesys/introduccion-programacion-codesys#:~:text=CoDeSys%20es%20una%20herramienta...)  

- Autonomy Logic. *OpenPLC Overview*. Disponible en: [https://autonomylogic.com/docs/openplc-overview/](https://autonomylogic.com/docs/openplc-overview/)  

- ProtoExpress. *Best Electronic Circuit Design Practices*. Disponible en: [https://www.protoexpress.com/blog/best-electronic-circuit-design-practices/](https://www.protoexpress.com/blog/best-electronic-circuit-design-practices/)  

- CIDEI. *Fundamentos de diseño electrónico*. Disponible en: [https://cidei.net/fundamentos-de-diseno-electronico/](https://cidei.net/fundamentos-de-diseno-electronico/)  



