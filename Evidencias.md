### Información importante del proyecto

- **Conexión en serie de baterías**

Se ha identificado un problema crítico relacionado con la conexión de las baterías, lo cual resulta en un cortocircuito y daño al módulo de protección de carga y descarga del circuito. Para garantizar el correcto funcionamiento, es imperativo corregir la configuración de las baterías, conectándolas correctamente en paralelo en lugar de en serie.

Imagen de modulo de protección carga y descarga quemado:

![ReguladorQuemado](https://github.com/234laura/ElectroEstaciones/assets/95302864/dd7f8bb1-dc82-4cec-a41e-c19a0374f5a2)

Imagen de la conexión correcta:

![Conectadocorrectamente](https://github.com/234laura/ElectroEstaciones/assets/95302864/f372d918-f272-4d1d-b5a3-7eb54645836b)

- **Programación del Módulo RFID**

Se experimentaron dificultades en la programación inicial y la correcta configuración de los pines del módulo RFID. La lectura de la dirección de la tarjeta no generaba resultados. Además, se identificó que la ausencia de un transistor en el buzzer también afectaba el funcionamiento inicial. Sin embargo, después de implementar la librería adecuada, realizar las conexiones correctas a los pines y agregar el transistor necesario al buzzer, se logró resolver estos problemas. A continuación una imagen que permite visualizar dichos errores que estabamos cometiendo:

![Modulo RIFD](https://github.com/234laura/ElectroEstaciones/assets/95302864/e3982174-5b5c-4dca-b3c3-b5d9bdc184a1) 

- **Circuito**

Se encontraron dificultades durante la etapa de diseño del circuito del solenoide, lo que resultó en la quema de dos diodos. Después de identificar y corregir estos errores, el solenoide funcionó correctamente. Así mismo, se pudo hacer la correcta integración del solenoide con el modulo RFID, el buzzer y los led. 

Esta es una imagen del circuito integrado:

![CircuitoMontado (1)](https://github.com/234laura/ElectroEstaciones/assets/95302864/742424e7-fb69-4274-8c80-f8fb1f40a7b0)


- **PCB**

En el proceso de diseño de la PCB, un error al seleccionar el microcontrolador generó complicaciones, obligándonos a realizar puentes con cables y cortes en la PCB existente. A pesar de estos contratiempos, el sistema finalmente funcionó correctamente.

Esta es una imagen del proceso:

![Soldando la PCB](https://github.com/234laura/ElectroEstaciones/assets/95302864/bbb60e42-b543-4925-b199-44f9391736cc)


- **Materiales usados para la electroestación**

Los materiales utilizados en la construcción de la estación de carga incluyen láminas de metal y madera. Se enfrentaron dificultades durante el proceso, especialmente en la soldadura y el corte preciso de las piezas de madera. Estos desafíos fueron superados para lograr la construcción exitosa de la estación.

![EstaciónCreación (2)](https://github.com/234laura/ElectroEstaciones/assets/95302864/6cf068d3-f69b-466c-8976-7aa58dcf3135)

![EstaciónCreación](https://github.com/234laura/ElectroEstaciones/assets/95302864/00013311-ff0a-4520-b0f7-4766681e5de8)

