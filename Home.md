#Zeon Compiler
ZeonCompiler, proyecto nacido de meses de trabajo e investigación, es un compilador creado para la clase de Compiladores. Este compilador maneja su propio lenguaje, el cual también tuvo que ser planificado y estructurado apropiadamente para su utilización.


Se buscará realizar la lectura de una línea en lenguaje de alto nivel, identificación de cada símbolo e interpretarlos como comandos, asignando variables necesarias y conversión  de estas instrucciones a lenguaje ensamblador, el cual subsecuentemente será convertido en hexadecimal y almacenado un archivo de extensión CHOP, finalmente recibido por la máquina virtual y retornando así un resultado lógico a estas instrucciones.


#Historia
Este compilador nació como proyecto de una clase y al crearlo buscamos que fuera lo más amistoso con el usuario posible, y que ayudará  a los nuevos programadores.


Durante los primeros pasos de su creación buscamos que cubriera todas las funciones básicas que un nuevo programador se puede encontrar al inciar.


En Septiembre se inició con con el desarrollo del lenguaje de bajo nivel, para crear el ensamblador, la máquina virtual y el desensamblador


El compilador per se se ideó en octubre y se buscó que fuera simple para el usuario final y que lo pueda entender bien sin necesidad de tener muchos conocimientos de programación.


La versión 1 del compilador salió el 8 de diciembre del 2016 y su interfaz de usuario el 11 de diciembre del 2016.

#Como Instalar
El compilador para poder funcionar necesita instalar su Máquina Virtual, y para poder instalar la máquina virtual  en Windows se requiere seguir los siguentes pasos de instalación para GCC

Para instalar GCC en Windows será necesario instalar Cygwin para poder acceder a una interfaz parecida a la de linux en windows. 

1.- Este programa lo puedes descargar del siguiente enlace : [Cygwin](https://cygwin.com/install.html )


2.- Mientras se está instalando Cygwin no te molestes en seleccionar paquetes, esos ya después instalaremos en la terminal los necesarios, solo presione next hasta que termine la instalación principal.


3.- Posteriormente y para hacer el proceso más rápido, mueve el instalador que descargaste a la carpeta de Cygwin que se localiza en `C:\cygwin` o `C:\cygwin64`


4.- Para instalar todos los paquetes necesarios abre el Command Prompt y te vas la carpeta mencionada arriba y escribes la siguiente línea:  
`C:\cygwin64>setup-x86_64.exe -q -P wget -P gcc-g++ -P make -P diffutils -P libmpfr-devel -P libgmp-devel -P libmpc-devel`

5.- Ahora abre la terminal de cygwin, lo puedes hacer con doble click en `Cygwin.bat` y escribirás las siguientes 2 lineas de codigo para descargar GCC

`$ wget http://ftpmirror.gnu.org/gcc/gcc-6.2.0/gcc-6.2.0.tar.gz`
`$ tar xf gcc-6.2.0.tar.gz`


6.- Para continuar crearemos una carpeta para realizar el build en ella
`$ mkdir build-gcc`
`$ cd build-gcc`
`$ ../gcc-6.2.0/configure --program-suffix=-6.2.0 --enable-languages=c,c++ --disable-bootstrap --disable-shared`

7.- ya solo es cuestión de instalarlo, va a tardar unos cuantos minutos.
`$ make -j4`
`$ make install`
`$ cd ..`

8.- ya para finalizar tienes que agregar los Path Variable a Windows
`C:\cygwin64\bin` es el de cygwin y también hay que agregar el de GCC
Una vez listo para instalar la máquina virtual hay que descargarla del repo de github: [Github VM](https://github.com/Mod-VM/ModVM )
Ya que tienes todo descargado, en Command prompt accedes a la carpeta donde lo descargaste y escribes lo siguiente: 
`g++ conversion.cpp main.cpp -o yourbinaryname.exe`
Siendo “yourbinayname” el nombre de el ejecutable de la máquina virtual. Llame este archivo "Funcionaplox.exe"


Finalmente, descarga el archivo .exe de ZeonCompiler en la misma carpeta que la maquina virtual ya compilada.

# Diseño

## Diagrama BNF
`Programa := <Bloque>`

`<Bloque> := ‘{‘ <Statement>* ‘} ’`

`<Statement> := <Declaration> || <Asignation> || <if> || <while> || <for> || <print>`

`<Declaration> := <Tipo> <Nombre_var> || <Tipo> <String_Declaration> || <Tipo> <Array_Declaration> || <Tipo> <ArrayString_Declaration>`

`<String_Declaration> := ‘string’ <Nombre_var> ‘,’ <Number>`

`<Array_Declaration> := ‘[’ <Number> ‘]’ <Nombre_var>`

`<ArrayString_Declaration> := ‘[‘ <Number> ‘]’ <Nombre_var> ‘,’ <Number>`

`<Asignation> := <Nombre_var> '=' <Bool_exp> || <Nombre_var> ‘=’ <string> `

`<Bool_exp> := <Comparison>(<Bool_op><Comparison>)*   //&& ||`

`<Comparison> := <Expretion>(<Comp_op><Expretion>)*`

`<Expretion> := <Factor>(<And_op><Factor>)*`

`<Factor> := <Terminal(<Mult_op><Terminal>)*`

`<Terminal> := <Number> || <Nombre_var> || '('<Bool_exp> ')'`

`<if> := 'if' '(' <Bool_exp> ')' <Bloque>`

`<while> := 'while' '('<Bool_exp> ')' <Bloque>`

`<for> := ‘for’ ‘(‘ <Asignation> ‘;’ <Bool_exp> ‘;’ <Expretion> ‘)’ <Bloque>`

`<print> := ‘print’ ‘(‘ <Nombre_var> “)” || printl`

`<Nombre_var> :=<alpha><alphanumeric>*`

`<Alpha>:= 'a'|| 'b'||...|| 'z'`

`<Alphanumeric> := <Alpha>||<Number>`

`<Number> := ('0'|| '1' || .... ||'9' )* [('.' ('0'|| '1' || .... ||'9')* )]`

`<Tipo> := ‘char’ || ‘string’ || ‘int ’ || ‘float’ || ‘double’`


## Listado de Tokens
`//0 char`

`//1 string`

`//2 int`

`//3 float`

`//4 double`

`//5 if`

`//6 else`

`//7 for`

`//8 while`

`//9 print`

`//10 read`

`//11 (`

`//12 )`

`//13 +`

`//14 -`

`//15 *`

`//16 /`

`//17 <`

`//18 <=`

`//19 >`

`//20 >=`

`//21 ==`

`//22 !=`

`//23 {`

`//24 }`

`//25 [`

`//26 ]`

`//27 =`

`//28 ;`

`//30 ,`

`//31 &&`

`//32 ||`

`//33 ! dead`

`//34 "`

`//35 '`

`//36 .`

`//37 number`

`//38 decimal`

`//39 “un string”`

`//40 “un char”`

`//41 printl`

`//42 decimal`

`//50 "variable"`

`//51 unrecognized`

## Explicación del código
La primera parte del desarrollo de este compilador es el análisis léxico. Primero se lee el texto introducido por el usuario caracter por caracter. El texto es leído y convertido en Tokens, implementado a través de una clase con un int index y un string valor. El index representa qué tipo de Token es, basado en la lista incluida previamente. Los Tokens se guardan en un arreglo y son utilizados en la siguiente etapa, que es el parseo. Aquí se utilizó el diagrama BNF para desarrollar la estructura de los métodos utilizados y cómo interactúan entre ellos. En veces un símbolo es traducido literalmente a un método, como lo son Programa(). Bloque(). Statement(), Declaration(), Assignment(). BoolExpretion(), Comparison(), Expretion(), Factor(), Terminal(), dentro del código principal en Comp.cs. A medida que se está evaluando la lista de Tokens se va generando el código de nivel bajo (rice) y el código en ensamblador (chop). El rice simplemente es impresó en consola y mostrado como string en la interface gráfica; el chop se guarda en un string a lo largo del parseo, y este string es guardado en un archivo llamado "vm.code" y se da la instrucción de correrlo por la máquina virtual. El resultado se mostrará en una nueva pantalla en consola. 


# Comandos
## Overview
Es importante tomar en consideración que, al redactar una instrucción, es necesario tomar en cuenta los comandos y palabras claves disponibles para utilizar, estas delimitaran las acciones que podremos ejecutar y los requerimientos que se pueden lograr.
Consideraciones
	Al escribir en el compilador, se debe tomar en cuenta que todas las instrucciones serán unificadas en una sola línea. Esta no debería tener símbolos no reconocidos. Espaciado entre cada comando es necesario, la cantidad de estos es irrelevante, mientras exista una separación; el punto y coma recibe un tratamiento idéntico.
Apertura y cerradura de línea
	Para poder proveer una línea de comandos es necesario delimitar el inicio y el final de las instrucciones, usando <{> y<}> al inicio y al final de la línea.
	
	Línea: { código }


## Declaración de Variables
La declaración de variables se lleva a cabo colocando el tipo de variable que se desea declarar, entre estas están las variables char, int, float, double y string. Esto será seguido de un espacio y se colocará después de el nombre de la variable declarada, esta puede puede ser completamente formada por letras,  o comenzado por una letra y seguido por números.
Existe un caso particular con strings, la longitud de la palabra está determinada en la declaración, agregando al nombre de la variable un coma después y finalmente el número de caracteres que componen el string que se planee declarar.
Lista de comandos:
int var
float var
double var
char var
string var,length


	Linea: {int matricula string nombre1,8}




## Asignación de valores
Para declarar una variable existen varios requerimientos que deben ser satisfechos para la realización del código. 
1) Las variables declaradas deberán ser concordantes al tipo que fueron asignadas.
	Chars = 1 carácter.
	String = Conjunto de caracteres.
	Int = Número entero
	Double = Numero de mayor magnitud; ocupa mayor memoria.
	Float=  Recibe números con punto decimal.
2) Es requerido para asignar un valor que la variable exista, en otras palabras, que haya sido declarada anteriormente. (Véase declaración de variables)
	Para la asignatura de valor, es necesario tomar el nombre de la variable, seguido de un signo de igual y finalizado por el valor deseado, siguiendo las limitaciones proporcionadas anteriormente.


	Linea: {int matricula string;nombres,4 matrícula= 12345678  nombre= “Lulu”}


## Arrays
En caso de que se busque implementar un array, es necesario por otra parte, en la declaración de variables, después de definir el tipo se agregaría un [num] donde num se refiere a la cantidad de valores a manejar el conjunto.
	
	Linea: {int[2] matrículas string[2] nombres,4}
	
Por otra parte la asignación seguiría un formato similar donde después de mencionar el nombre del conjunto, se adjuntara de igual manera un par de corchetes <[pos]>, seguido por un <=> y finalizado por el valor a asignar.


	Linea: {int[2] matrículas string[2];nombres,4 matrículas[0]= 12345678  nombres[0]= “Lulu”}
	
## Operaciones
Durante la asignatura de variables, es perfectamente posible sumar, restar, multiplicar y dividir (+, -, *, /) dos valores particulares y guardar el número en otra variable, esto se utiliza en la asignación de valores, después de la colocación de <=> se posicionará la operación a realizar con las variables.
	
	Linea: {int numA int numB numA = 5 numB = numA+5 }


## Impresión
La impresión consiste en un comando <print>, seguido por un paréntesis <(>, la variable a imprimir, y finalmente un paréntesis de clausura <)>. 


Linea: {int numA int numB numA = 5 numB = numA+5 print(numB)}
Printed: 10.


La impresión de línea por otra parte, es un comando más simple, con tan solo tener que utilizar printl es suficiente, al momento de impresion agregara una linea mas a la impresión.


        Linea: {int numA int numB numA = 5 numB = numA+5 printl print(numB)}
	Printed: 
		  10.
## Comparaciones
Las comparaciones permiten observar dos variables y determinar cual alguna relación que puede ser utilizada, Las comparaciones se pueden efectuar con todos los siguiente comandos, y se pueden aplicar a condicionales y ciclos. Estas pueden ser:
* < : menor que
* > : mayor que
* == : igual que
* <= : menor o igual que
* >= : mayor o igual que
* != : diferente a


        Linea: {int numA int numB numA = 5 numB = numA+5 while(numA < numB){  numA=numA+1 print(numA) }}
        Print: 56789


## Ciclos 
La implementación de ciclos es altamente similar a lo que usualmentes podría ver en cualquier lenguaje estándar. En este caso se implementaron while y for.




### Ciclos -While-
While funciona de manera casi idéntica a lo usual, se utiliza el comando <while> seguido por un paréntesis <(>, seguido de una comparación, cerrando con paréntesis <)>. De igual manera que la línea original, estará delimitada por <{> y <}>. Una vez delimitado el comando se permitirá que se abra una nueva “línea” que se llevará a cabo hasta que se logre la condicional. Esta funciona como la línea de mayor alcance, pudiendo a su vez almacenar más whiles, fors, ifs, etc. Esto aplica igual con for e if.

	Linea: {int numA int numB numA = 5 numB = numA+5 while(numA < numB){ print(numA) numA=numA+1}}
	Print: 56789


### Ciclos - For -
Este ciclo tiene una limitación que no se encuentra usualmente en este comando, no es posible declarar una variable dentro de este, pero si es posible realizar asignación. La sintaxis es lo que se puede esperar, se comienza con un <for>, seguido por una apertura de paréntesis <(>, seguido por una asignatura de valor, a su vez seguido por un <;>, despues una comparacion, terminando con una operacion y un paréntesis <)>, se abre una línea y se puede poner código dentro.


	Linea: {int numA int numB numA = 5 printl for(numB = numA+5 ; numA < numB ; numA=numA+1){ print(numA) }}
	Print: 56789
## If 
El if funciona como condicional, si la condición se cumple el código dentro de la línea se efectuará, si no se cumple se omitirá. La sintaxis es idéntica a while, solo reemplazando el comando inicial <if> seguido de paréntesis <(>, seguido de una comparación y terminando con <)>. 

	Linea: {int numA int numB numA = 5 numB = numA+5 if(numA < numB){ print(numA)} printl print(numB)}
	Print: 5
	         10


## Read
Permite al usuario la posibilidad de agregar valor por sí mismo, este solo funciona para asignatura de variables, no para declaración, esto significa que si no se establecen variables antes de la lectura habrá errores al momento de correrlo. La sintaxis es altamente sencilla. Se comienza con el uso de read, seguido por un paréntesis <(>, el nombre de la variable a asignar valor, y finalmente se cierra el paréntesis <)>

	Linea: {int valor read(valor) valor= valor +2 print(valor)}
	User input: 8
	Print: 10

# Licencia
Este proyecto está protegido bajo la licencia el MIT.

> Copyright (c) 2016 TryhardTeam
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# Usos
Algunos de los ejemplos que se pueden realizar con nuestro lenguaje

### Hola Mundo
    {
    String mundo,20
    mundo = “Hola mundo”
    print(mundo)
    }

### Uso de reads
    {
    int meta
    int salida
    salida = 0
    read(meta)
    while(salida<meta){
        print(salida)
        }
    }



### Fibonacci
    {
    int a
    a=1
    int b
    b=1
    int d
    read(d)
    int c
    while(a<d)
    {
       print(a)
       printl
       c=b
       b=a+b
       a=c
       }
    }
