# DESCRIPCIÓN DE LA CLASE SCANNER 
Primeramente Java tiene dos tipos de metodos uno llamado System.in, la cual obtiene la informacion de usuario. Sin embargo, Sytem.in no es tan simple como System.out. La razon porque no es tan facil es porque System.in solo lee la informacion en bytes. Bytes no nos sirve de mucho ya que los programas usualmente trabajan con valores de otro tipo (integrales, Strings, bool, etc). Para solucionar este problema usamos la clase Scanner. La clase Scanner esta diseñado para leer los bytes y convertirlo en valores primitivos (int, double, bool, etc) o en valores String.

# MODO DE USO
1. Escribir el import
La clase Scanner se encuentra en el paquete java.util por lo tanto se debe incluir al inicio del programa la instrucción:
import java.util.Scanner;
2. Crear un objeto Scanner
Tenemos que crear un objeto de la clase Scanner asociado al dispositivo de entrada.
Si el dispositivo de entrada es el teclado escribiremos:
Scanner sc = new Scanner(System.in);
Se ha creado el objeto sc asociado al teclado representado por System.in
Una vez hecho esto podemos leer datos por teclado.
(Los dispositivos de entrada pueden variar)

# EJEMPLOS
1. Ejemplo de lectura por teclado de un número entero:
int n;
System.out.print("Introduzca su edad: ");
n = sc.nextInt();

2. Ejemplo de lectura de un número de tipo double:
double x;
System.out.print("Introduzca su estatura: ");
x = sc.nextDouble();

3. Ejemplo de lectura de una cadena de caracteres:
String s;
System.out.print("Introduzca su nombre: ");
s = sc.nextLine();

# DATO ADICIONAL 
La clase Scanner está disponible a partir de Java 5