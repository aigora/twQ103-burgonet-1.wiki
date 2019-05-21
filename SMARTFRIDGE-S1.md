![](https://github.com/aigora/twQ103-burgonet-1/blob/master/logo.png)
#  SMARTFRIDGE S1

### ¿QUÉ ES SMARTFRIDGE?
SmartFridge S1 es lo último en tecnología e innovación en el mundo de los frigoríficos y neveras. Puede parecer un frigorífico normal, pero es mucho más que eso... SamuSung Electronics ha revolucionado por completo el mundo de los electrodomésticos con esta nueva nevera. 

El exclusivo diseño otorgado por nuestros ingenieros de SamuSung Electronics hacen de SmartFridge S1 una obra maestra de la tecnología moderna.

No te quedes sin ella.
***
### ¿POR QUÉ NECESITAS A SMARTFRIDGE S1 EN TU VIDA?
¿Por qué necesitas a SmartFridge S1 en tu vida? Buena pregunta. Parece difícil de responder. Al contrario.
Con su elegante y sofisticado diseño y menú sencillo de usar, SmartFridge se convierte en tu mejor asistente de cocina, pues con él no es necesario que abras la nevera para ver qué hay en ella. Entre otras de sus muchas funcionalidades, te recuerda el precio que te has gastado en cada producto, para esas personas cuyos bolsillos andan un poco sueltos...

Además, SmartFridge es la nevera menos contaminante y que menos energía consume del mercado, ganando así el Premio 2019 a la Eficiencia Electrodoméstica otorgado por Siamenses.

Nueve de cada diez usuarios que han probado SmartFridge han quedado más que satisfechos con nuestro producto. Parece que habla por sí sólo.
***
### DIAGRAMA DE FLUJO DE LOS PROCESOS REALIZADOS POR EL PROGRAMA

![](https://github.com/aigora/twQ103-burgonet-1/blob/master/Untitled%20Diagram-2.png)
***
### MENÚ DE INTRODUCCIÓN
Bien, comencemos a ver por partes qué realiza el programa detrás del exitoso SmartFridge:

Primeramente, se crea una estructura (con variables de nombre, cantidad, precio y caducidad), seguido de un fichero de texto llamado "milista.txt", en el que se implementa un read para poder leer en dicho fichero todo aquello que escribamos mediante un fscanf a las variables de la estructura.

Después, mediante dos funciones llamadas inicio y título, se imprime por pantalla el texto introductorio del programa. Mediante un system("pause") y un system("cls") pasamos de esa pantalla al menú inicial, donde observamos que hay una serie de opciones que veremos más adelante. El título aparece no sólo en en menú, sino que también aparece en las sucesivas opciones mediante la llamada a la función dentro de los case.
 
![](https://github.com/aigora/twQ103-burgonet-1/blob/master/INICIO.png)

Finalmente, como parte visual, el programa aparece escrito en letras blancas y un fondo azul (éste va cambiando de color dependiendo de la opción que escojamos). Esto se realiza mediante system("número para color del fondo y letra para color del texto").

![](https://github.com/aigora/twQ103-burgonet-1/blob/master/T%C3%8DTULO-MEN%C3%9A.png)
***
### INSERTAR UN PRODUCTO EN SMARTFRIDGE S1
Pasemos ahora a la primera opción del menú, insertar un producto:

Escogemos el case 1. Después, el programa abre un fichero llamado "milista.txt" y, mediante un scanf, vamos asignando el nombre del producto, la cantidad de éste a ingresar, su precio y los días restantes para que caduque a la variable nprod. Este nprod está implementado, a su vez, en la estructura de productos que hemos creado previamente.

El usuario introduce los datos requeridos por el programa y, tras hacerlo, te devuelve al menú principal. 

![](https://github.com/aigora/twQ103-burgonet-1/blob/master/INGRESAR%20PRODUCTO.png)
***
### VER EL CONTENIDO DE SMARTFRIDGE S1
Veamos cuál es el código para la segunda opción del menú, consultar listado:

Escogemos el case 2. Si previamente no se ha introducido ningún producto, el programa te devuelve al menú principal. Si ya se han añadido productos al fichero, entonces, mediante un bucle for(i=0; i<nprod; i++), el programa imprime por pantalla aquellos datos guardados en el fichero y asignados a las variables de la estructura productos mencionada anteriormente.

![](https://github.com/aigora/twQ103-burgonet-1/blob/master/CONSULTAR%20LISTADO.png)
***
###  GUARDAR LOS DATOS Y SALIR DE SMARTFRIDGE S1
Finalmente, observemos el código necesario para la tercera opción del menú, guardar y salir:

Escogemos el case 3. Ahora usamos el fichero que hemos creado anteriormente pero, en vez de usar un read, usaremos un write para poder escribir en él. Abrimos el fichero y en él, mediante otro bucle for(i=0; i<nprod; i++), se imprimen en el fichero los datos que el usuario haya ingresado.

Tras esto, se cierra el fichero y el programa genera un archivo.txt con los datos introducidos por el usuario. Finalmente, el programa se despide con una frase amistosa y se sale del bucle do en el que se encontraban los switch-case.

![](https://github.com/aigora/twQ103-burgonet-1/blob/master/GUARDAR%20Y%20SALIR.png)

Cabe destacar también que en los switch-case existe un case "default", que te devuelve al menú principal del programa por si no has marcado la opción correcta que te ofrecía el menú.

***