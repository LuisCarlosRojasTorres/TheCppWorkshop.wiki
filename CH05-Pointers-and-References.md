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
![Output](images/CH05-Pointers/img01.PNG)

## Pointers a Arrays
- `Arrays` y `pointers` son practicamente indistinguibles en `C++` e.g. un `pointer` al inicio de un `array`, el `address`, y el nombre de este significan lo mismo.
- Al ser cada uno de los elementos de un `array` una variable se puede utilizar ele operador `&` para obtener el `address` del elemento y asignarlo a un puntero.
- Por ejemplo el código siguiente asigna al puntero `ptr` el quinto elemento del array `v`.

``` cpp
    ptr = &v[4];
```
- En estas circunstancias un `pointer` funciona como un array en `C++`. Si `ptr` apunta a `v[4]`, entonces `ptr[1]` apunta a `v[5]` y consecuentemente `ptr[2]` apunta a `v[6]`.

``` cpp
    int a[10] = { 0,2,4,6,8,10,12,14,16,18};
    int *ptr_a = nullptr;

    ptr_a = &a[5];

    std::cout << "*ptr_a  :" << *ptr_a << "    ,    a[5]:" << a[5] << std::endl;
    std::cout << "ptr_a[0]:" << ptr_a[0] << "    ,    a[5]:" << a[5] << std::endl;
    std::cout << "ptr_a[1]:" << ptr_a[1] << "    ,    a[6]:" << a[6] << std::endl;
    std::cout << "ptr_a[2]:" << ptr_a[2] << "    ,    a[7]:" << a[7] << std::endl;
```
![Output](images/CH05-Pointers/img02.PNG)

## Aritmética de Pointers



## Pointers a Pointers

