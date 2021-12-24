## Introducción
- Un `pointer` apunta a otra variable.
- Tienen `type` un pointer de tipo `int` solo puede apuntar a un `int`.
- Como toda variable tienen que ser inicializados, caso contrario van a almacenar un monton de datos aleatorios (garbage). La forma correcta es usando la constante `nullptr`.
- Pueden iterar en `arrays`, `linked data structures` etc.
- Son útiles porque pueden pasar un gran `array`  u `objeto` que copiarlo.

## Pointers
- Almacenan el `address` de otra variable.
- Son declarados con su `type` y un `*`:  `int *ptr`.

### The & address operator
- Retorna el `address` de su argumento.
``` cpp
int *ptr_i = &i;
```
- Si el `pointer` no es inicializado como toda variable en `C++` tendrá valores random. 
Para evitar esto se inicializa con `nullptr`, que es lo mismo que inicializar con `0` o con `NULL`.

``` cpp
int *ptr_i = nullptr;
int *ptr_i = 0;
int *ptr_i = NULL;
```
### The * dereference operator
- Si un `pointer` apunta a una variable `i` (es decir almacena s dirección), entonces `*ptr_i` es la variable `i`.
- Obs: Si se usa `*` (el operador `dereference`) en un `pointer` que apunta a `nullptr` el programa hará `CRASH`.

``` cpp
    int i = 4;
    //Inicializacion inmediata
    int *ptr_1 = &i;
    //Inicialización en 2 pasos
    int *ptr_2 = nullptr;
    ptr_2 = &i;

    std::cout << "VARIABLE y ADDRESS : " << std::endl;
    std::cout << " - variable (i): " << i << std::endl;
    std::cout << " - address de i (&i): " << &i << std::endl; 
    
    std::cout << "PUNTEROS : " << std::endl;
    std::cout << " - puntero1 a i (ptr_1): " << ptr_1 << std::endl;
    std::cout << " - puntero2 a i (ptr_2): " << ptr_2 << std::endl;

    std::cout << "PUNTEROS DEFERENCIADOS: " << std::endl;
    std::cout << " - *ptr_1: " << *ptr_1 << std::endl; 
    std::cout << " - *ptr_2: " << *ptr_2 << std::endl; 
```
![Output](images/CH05-Pointers/img00.PNG)

## Pointers a Arrays
Para los ejemplos en esta sección vamos a definit el `array` `int []a` como:

``` cpp
int a[] = { 11,22,33,44,55,66,77,88,99 };
```
- `Arrays` y `pointers` son practicamente indistinguibles en `C++` e.g. un `pointer` al inicio de un `array`, el `address` de su primer elemento , y el nombre del `array` significan lo mismo.
- `C++` convierte el nombre de un array en un `pointer` a `a[0]`. Mas aún si `ptr_a` y `a` son un `pointer` y un `array` respectivamente  la expresión `ptr_a = a` asigna el `address` del primer elemento de `a` a `ptr_a`, tal como puede verse en el siguiente ejemplo.

    ``` cpp
    int *ptr_a = nullptr;
    ptr_a = a;
    std::cout << " - &a[0]  : " << &a[0] << std::endl; 
    std::cout << " -  &a    : " << &a    << std::endl;
    std::cout << " -  ptr_a : " << ptr_a << std::endl;
    ```

    ![Output](images/CH05-Pointers/img01.PNG)

- Al ser cada uno de los elementos de un `array` una variable se puede utilizar ele operador `&` para obtener el `address` del elemento y asignarlo a un puntero.
- Por ejemplo el código siguiente asigna al puntero `ptr` el quinto elemento del array `v`.

``` cpp
    ptr = &v[4];
```
- En estas circunstancias un `pointer` funciona como un array en `C++`. Si `ptr` apunta a `v[4]`, entonces `ptr[1]` apunta a `v[5]` y consecuentemente `ptr[2]` apunta a `v[6]`.

``` cpp    
    int *ptr_a = nullptr;

    ptr_a = &a[5];

    std::cout << "*ptr_a  :" << *ptr_a << "    ,    a[5]:" << a[5] << std::endl;
    std::cout << "ptr_a[0]:" << ptr_a[0] << "    ,    a[5]:" << a[5] << std::endl;
    std::cout << "ptr_a[1]:" << ptr_a[1] << "    ,    a[6]:" << a[6] << std::endl;
    std::cout << "ptr_a[2]:" << ptr_a[2] << "    ,    a[7]:" << a[7] << std::endl;
```
![Output](images/CH05-Pointers/img02.PNG)

## Aritmética de Pointers
- Si un puntero `ptr_a` apunta al elemento `n` del `array` `a`, la expresión `ptr_a + k` (donde `k` es un `int`) representará al elemento  `n + k` del `array`. 
- Si un puntero `ptr_a` apunta al elemento `n` del `array` `a`, la expresión `ptr_a - k` (donde `k` es un `int`) representará al elemento  `n - k` del `array`. 

``` cpp
    int *ptr_a = &a[4];

    std::cout << "- ptr_a-2   : " << ptr_a - 2 << " - *(ptr_a-2) : " << *(ptr_a - 2) << std::endl;
    std::cout << "  &a[2]     : " << &a[2] << " -  a[2]      : " << a[2] << std::endl << std::endl;
    
    std::cout << "- ptr_a-1   : " << ptr_a - 1 << " - *(ptr_a-1) : " << *(ptr_a - 1) << std::endl;
    std::cout << "  &a[3]     : " << &a[3] << " -  a[3]      : " << a[3] << std::endl << std::endl;
    
    std::cout << "- ptr_a     : " << ptr_a << " - *ptr_a     : " << *ptr_a << std::endl;
    std::cout << "  &a[4]     : " << &a[4] << " -  a[4]      : " << a[4] << std::endl << std::endl;

    std::cout << "- ptr_a+1   : " << ptr_a + 1 << " - *(ptr_a+1) : " << *(ptr_a + 1) << std::endl;
    std::cout << "  &a[5]     : " << &a[5] << " -  a[5]      : " << a[5] << std::endl << std::endl;

    std::cout << "- ptr_a+2   : " << ptr_a + 2 << " - *(ptr_a+2) : " << *(ptr_a + 2) << std::endl;
    std::cout << "  &a[6]     : " << &a[6] << " -  a[6]      : " << a[6] << std::endl << std::endl;
```
![Output](images/CH05-Pointers/img03.PNG)
- Dos `pointers` de un mismo `array` se pueden restar y el resultado es el número de elementos entre los dos `pointers`.

``` cpp 
    int* ptr_3 = &a[3];
    int* ptr_3b = &a[3];
    int* ptr_5 = &a[5];
    int* ptr_7 = &a[7];

    std::cout << " - ptr_3b - ptr_3  : " << (ptr_3b - ptr_3) << std::endl;
    std::cout << " - ptr_5 - ptr_3   : " << (ptr_5 - ptr_3) << std::endl;
    std::cout << " - ptr_7 - ptr_3   : " << (ptr_7 - ptr_3) << std::endl;
```
![Output](images/CH05-Pointers/img04.PNG)

- Dos `pointers` de un mismo `array` pueden ser sometidos a cualquiera de los operadores relacionales `==`, `!=`, `<` `>`.

``` cpp 
    int* ptr_3 = &a[3];
    int* ptr_3b = &a[3];
    int* ptr_5 = &a[5];
    int* ptr_7 = &a[7];

    std::cout << " - ptr_3 < ptr_5  : " << (ptr_3 < ptr_5) << std::endl;
    std::cout << " - ptr_5 > ptr_3  : " << (ptr_5 > ptr_3) << std::endl;
    std::cout << " - ptr_7 < ptr_3  : " << (ptr_7 < ptr_3) << std::endl;
    std::cout << " - ptr_3 == ptr_3b  : " << (ptr_3 == ptr_3b) << std::endl;
    std::cout << " - ptr_3 != ptr_3b  : " << (ptr_3 != ptr_3b) << std::endl;
```
![Output](images/CH05-Pointers/img05.PNG)

### Ejemplo de aplicación

Podemos utilizar estos conceptos para iterar sobre un `array`.
- Como dije el nombre del vector `a` y `&a[0]` significan lo mismo por tanto el **inicio** del bucle for puede ser tanto `int *ptr = a` como `int *ptr = &a[0]`.
- El `pointer` en el bucle avanzará hasta el elemento `9` así que el límite superior es `ptr < &a[9]`.
``` cpp
int a[] = { 11,22,33,44,55,66,77,88,99 };

for (int *ptr = a; ptr <= &a[8]; ptr++) {
    std::cout << "ptr: " << ptr << " - *ptr: " << *ptr << std::endl;
}
```
![Output](images/CH05-Pointers/img06a.PNG)

Sin embargo esta implementación tiene el problema de requerir conocer el tamaño del `array a` que en este caso es `9`.

Hay una forma **alternativa** de expresar el número de elementos del `array` (`sizeof(a)/sizeof(a[0])`), siendo así el bucle for queda de la siguiente forma:

``` cpp
int a[] = { 11,22,33,44,55,66,77,88,99 };

for (int *ptr = a; ptr < a + sizeof(a)/sizeof(&a[0]); ++ptr) {
    std::cout << "ptr: " << ptr << " - *ptr: " << *ptr << std::endl;
}
```




## Pointers a Pointers

