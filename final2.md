# Programación Declarativa - Examen Final 2

Este examen final tiene una duración de 2hs.

Contestá todos los ejercicios en un mismo módulo.

Este examen es con libro abierto.

El examen es sobre 100 puntos, con 50 puntos para aprobarlo.

## 1. Tipos de datos algebraicos, recursión (40 puntos)

Considerá el tipo de dato siguiente para representar los naturales:

~~~haskell
data Nat = Cero | S Nat
  deriving Show
~~~

El constructor S significa “sucesor de”. Este tipo no puede representar números negativos.

Por ejemplo el número 3 es representado por el valor `S ( S ( S Cero ))).`


 1. Definir `toInt :: Nat -> Integer`.
 2. Definir `fromInt :: Integer -> Maybe Nat`.
    Si `n` es negativo, `fromInt n` vale `Nothing`.
    Se puede definir por recursión, o usando foldl.
 3. Definir `sumaNat :: Nat -> Nat -> Nat` que suma dos naturales (sin usar ni volver a definir `fromInt` y `toInt`).
 4. Definir `sumaNats :: [Nat] -> Nat` usando `toInt` y `sum`.
 5. Definir `sumaNats' :: [Nat] -> Nat` usando la función `foldl`.
 6. Definir la función `esPar :: Nat -> Bool` por recursión (recordá que `Cero` es par).
 7. Implementar `cabezas :: [[a]] -> [a]`, que dada una lista de listas,
    devuelve una lista de listas donde:
    * se eliminan las listas vacías dadas en entrada
    * nos quedamos con el primer elemento de las otras listas (las no vacías)
    Se debe usar pattern matching y guardas (no usar `head` o `null`).
    Ejemplo : `cabezas ["","abc","hola",""] == "ah"`.
 8. Defini por recursion la función `menorA :: Int -> [Int] -> [Int]`
    que recibe un número `n` y una lista de números `l`, y devuelve la
    sublista de `l` de los menores a `n`. 
     `menorA 20 [23,5,16,38,11,24] == [5,16,11]`

## 2. Validar tarjetas de crédito (40 puntos)

En este ejercicio, vas a implementar el algoritmo de validación para
números de tarjetas de crédito. El algoritmo sigue los pasos siguientes:

* Duplicar el valor de uno de cada dos dígitos, empezando desde la derecha.
  Por ejemplo, `[1,3,8,6]` se vuelve `[2,3,16,6]`.
* Sumar todos los dígitos. Por ejemplo, `[2,3,16,6]` se vuelve `2+3+1+6+6 = 18`.
* Calcular el resto cuando esa suma es dividida por 10. En el ejemplo
  anterior, el resto sería `8`.
* Si el resultado es `0` entonces el número es válido.

### 2.1

Necesitamos descomponer un número en su último dígito y el resto
del número. Escribí las funciones siguientes:

~~~haskell
ultimoDigito :: Integer -> Integer
sacarUltimoDigito :: Integer -> Integer
~~~

Estas funciones no requieren definición recursiva, buscá la definición los operadores aritméticos siguientes: `mod`, `div`.

Ejemplos:

~~~haskell
ultimoDigito 123 == 3
ultimoDigito 0 == 0
sacarUltimoDigito 123 == 12
sacarUltimoDigito 5 == 0
~~~

### 2.2

Para descomponer un número en sus dígitos, definí (por recursión) la función:

~~~haskell
aDigitos :: Integer -> [Integer]
~~~

`aDigitos` debe convertir enteros positivos en una lista de dígitos.
Para 0 o valores negativos, debe devolver la lista vacía.

Ejemplos:

~~~haskell
aDigitos 1234 == [1,2,3,4]
aDigitos 0 == []
aDigitos (-17) == []
~~~

### 2.3

Una vez que tenemos los dígitos en el orden correcto, necesitamos
duplicar uno de cada dos. Definí la función:

~~~haskell
doblarUnoDeDos :: [Integer] -> [Integer]
~~~

Recordá que `doblarUnoDeDos` debería duplicar cada otro número empezando
desde la derecha.

Es mucho más fácil llevar a cabo esta operación sobre una lista de dígitos
que está en orden inverso. Probablemente vas a necesitar definir unas
funciones auxiliares para que eso ande.

Ejemplos:

~~~haskell
doblarUnoDeDos [8,7,6,5] == [16,7,12,5]
doblarUnoDeDos [1,2,3] == [1,4,3]
~~~

### 2.4

La salida de `doubleEveryOther` es una mezcla de números de uno y dos
dígitos. Definí la función

~~~haskell
sumarDigitos :: [Integer] -> Integer
~~~

para calcular la suma de todos los dígitos.

Ejemplo:

~~~haskell
sumarDigitos [16,7,12,5] = 1 + 6 + 7 + 1 + 2 + 5 = 22
~~~

### 2.5

Definí la función

~~~haskell
validar :: Integer -> Bool
~~~

que indica si un entero es un número válido de tarjeta de crédito.

Esta función usa todas las funciones definidas en las partes anteriores.

Ejemplos:

~~~haskell
validar 4012888888881881 == True
validar 4012888888881882 == False
~~~

## 3. Tipo de datos Lista Asociativa (20 puntos)

Pegá al principio del módulo el código siguiente:

~~~haskell
import Data.List (intercalate)
~~~

y después de los ejercicios anteriores:

~~~
-- Tipo de lista asociativa
data ListAssoc a b = Nil | Nodo a b (ListAssoc a b)
~~~

 1. Implementá la instancia de esta lista para la clase `Show`,
    de tal manera que la lista se imprima como si fuera una lista de
    tuplas:

~~~haskell
show Nil == "[]"
show (Nodo 1 2 (Nodo 2 3 Nil)) == "[(1,2),(2,3)]"
~~~

   Para insertar las comas entre cada tupla, es recomendable usar la función `intercalate`.

 2. `comodin :: Int -> ListAssoc Int Int` que, dada un entero positivo `n`,
    construye un lista asociativa de `n` entradas desde `n` hasta `1`, cada
    entrada teniendo asociado el valor 0. Por ejemplo:

    ~~~haskell
    comodin 1 == Nodo 1 0 Nil
    comodin 3 == Nodo 3 0 (Nodo 2 0 (Nodo 1 0 Nil))
    comodin 0 == Nil
    ~~~

 3. Implementá `existe :: Eq a => ListAssoc a b -> a -> Bool` que dada una lista y una
    clave devuelve `True` si la clave está y `False` en caso contrario.

 4. Implementa `unicas :: Eq a => ListAssoc a b -> Bool` que indica si todas las claves de
    la lista asociativa son únicas. Si alguna clave está repetida, la función tiene que devolver `False`.
    Pensá en una implementación elegante que use alguna función que definiste anteriormente.
