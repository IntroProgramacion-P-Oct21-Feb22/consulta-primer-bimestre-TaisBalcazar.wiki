### Por: Jostin Alvarado y Tais Balcázar
# Lenguaje de programación Python
## Conceptos
Python es un lenguaje de programación de alto nivel que se utiliza para desarrollar aplicaciones de todo tipo. A diferencia de otros lenguajes como Java o .NET, se trata de un lenguaje interpretado, es decir, que no es necesario compilarlo para ejecutar las aplicaciones escritas en Python, sino que se ejecutan directamente por el ordenador utilizando un programa denominado interpretador, por lo que no es necesario “traducirlo” a lenguaje máquina. 

Python es un lenguaje sencillo de leer y escribir debido a su alta similitud con el lenguaje humano. Además, se trata de un lenguaje multiplataforma de código abierto y, por lo tanto, gratuito, lo que permite desarrollar software sin límites. Con el paso del tiempo, Python ha ido ganando adeptos gracias a su sencillez y a sus amplias posibilidades, sobre todo en los últimos años, ya que facilita trabajar con inteligencia artificial, big data, machine learning y data science, entre muchos otros campos en auge. 

(Robledano, 2019)

## Ventajas
* La limpieza de sintaxis de Python es una de las principales ventajas. Dicha limpieza permite desarrollar programas con mayor rapidez y con menos líneas de código, con la con siguiente reducción de los errores, algo de mucha mayor importancia en programadores principiantes.
* El tipado dinámico puede ser considerado como una ventaja en la medida que también reduce la posibilidad de errores al reducir la cantidad de notación envuelta en un programa, permitiendo al estudiante enfocarse directamente en el problema que está resolviendo.
* Al ser un código interpretado línea a línea, la respuesta inmediata del intérprete habilito una rápida e interactiva demostración de los conceptos de programación*  envueltos en un problema en particular.
* La indentación, usada para delimitar la estructura del programa permitiendo establecer bloques de código, es una de las mayores ventajas de Python pues obliga a los estudiantes a adquirir hábitos correctos al escribir programas
* Las listas de Python son similares a los arreglos de todos los lenguajes, pero con la particularidad de que son totalmente heterogéneos. Los ciclos proveen un mecanismo integrado para la iteración sobre las listas. El diccionario integrado de Python permite introducir conceptos y usos relacionados con este tipo de datos de una manera sencilla.
* Una de las principales ventajas de este tipo de desarrollo es que los estudiantes tienen acceso a los códigos fuentes de desarrolladores experimentados, lo que les permite observar de primera mano las mejores prácticas y facilitaría a los estudiantes más aventajados la posibilidad de avanzar mucho.
* El mecanismo integrado de documentación de Python es también una ventaja, pues enseña la importancia de la documentación al mismo tiempo que crea buenos hábitos en este sentido.(Mendive, 2013)
## Desventajas 
* Problemas con hosting: existen muchos servidores que no soportan Python y en caso de hacerlo, su configuración suele ser compleja.
* Librerías incorporadas: a pesar de incluir un compendio de librerías populares (por ejemplo: kivy, requests, scapy, entre otras), algunas de esas no son necesarias o se usan muy poco. Respecto a estas últimas, te menciono como ejemplo aquellas que sirven para trabajar con HTTP. En este caso puedes optar por usar librerías de terceros.
* Lentitud al ejecutar múltiples hilos: a pesar de que no necesita compilarse, si quieres ejecutar múltiples hilos de programación puede que no aproveches toda la potencia de tu PC. Por ejemplo, pueden surgir errores por parte del intérprete o simplemente tener problemas para usar todos los núcleos del procesador.
* No dispone de buena documentación: Python no cuenta con buena documentación, por lo que puedes tener problemas para comprender algunas librerías y ciertas estructuras, sobre todo si no has programado antes. 
* Curva de aprendizaje: aunque el lenguaje es comprensible, para el desarrollo web puede tomar algo de tiempo aprenderlo, sobre todo si no se tiene ninguna idea sobre programación orientada a objetos.
* No tiene identificadores protegidos: a diferencia de otros tipos de lenguajes como PHP, Python no cuenta con identificadores protegidos, por lo que los métodos empleados son públicos.
* Simulaciones: para simulaciones físicas el lenguaje Python puede resultar complejo, ya que no trabaja con matrices por defecto, tal como ocurre con otros lenguajes como Matlab. En definitiva, este lenguaje te es útil siempre que no dependas de una matriz o tengas que trabajar con un vector complejo, ya que de lo contrario debes importar bibliotecas. (Cedeño, 2020)
## Empresas que lo usan 
1. Industrial Light and Magic (ILM)
1. Google
1. Facebook
1. Instagram
1. Spotify
1. Quora
1. Netflix
1. Dropbox
1. Reddit
1. Electronic Arts
1. Datadog

(Salcedo, 2018)
## Procesos de instalación
1. Ingresa a la dirección URL del sitio de Python es: https://www.python.org/
1. Debes ir al apartado de Downloads, donde debes seguir el link sombreado en azul Python 3.7.x:
1. En el link que se abre, deberás ir a la sección Files. Donde se muestran todas las versiones de python para distintas plataformas y sistemas operativos. Se puede observar una pantalla como lo siguiente:
1. En este apartado deberemos elegir Windows x86 executable installer (32 bits), o Windows x86-64 executable installer, dependiendo de si tu computadora es de 64 bits o 32 bits.
1. Una vez descargado, ejecutamos el instalador. No olvidar marcar la casilla que dice: Añadir Python 3.7 al Path. 
1. Luego, dar click en Instalar Ahora (Install Now).
## Realizar algunos ejemplos con lenguaje Python
* ### Para imprimir un número o texto en pantalla, usamos la función Print
 print(‘Hola mundo’)
* ### Para recibir un texto por el usuario, empleamos la función Input
texto=input('Introduzca un numero: '))
* ### Si queremos recibir un número, tenemos que convertirlo con la función Int
num = int(input('Introduzca un numero: '))
* ###  Estructuras condicionales

//Introducir un numero por teclado y decir si es par o impar

num = int(input('Introduzca un numero: '))
ifnum % 2 == 0:
print('Par')
else:
print('Impar')
* ###  El bucle de tipo for
//Ejemplo for, imprime los 20 primeros números en una linea

for i in range(20):
print(i, end=" ") #imprimir numero, sin salto linea
print() #lineavacia

(Llamas, 2016)
## Bibliografía 
* Robledano, Á. (23 de Septiembre de 2019). openwebinars. Obtenido de openwebinars: https://openwebinars.net/blog/que-es-python/
* Mendive, R. M. (2013). Viabilidad de Python en la enseñanza de la programación. Mendive, 3-5.
* Cedeño, A. (20 de 02 de 2020). blogueropro. Obtenido de https://blogueropro.com/blog/ventajas-y-desventajas-de-usar-python-en-la-programacion-web
* Salcedo, L. (18 de 06 de 2018). Pythondiario. Obtenido de https://pythondiario.com/2018/06/9-empresas-de-internet-que-utilizan.html
* Llamas, L. (13 de 01 de 2016). luisllamas.es. Obtenido de luisllamas.es: https://www.luisllamas.es/primer-programa-python/






