
# Casos de prueba para la clase Integer en Java
Esta página contiene una lista de casos de prueba que se pueden implementar para la clase Integer en Java. Los casos de prueba se implementan utilizando el framework de pruebas TestNG.

## Pasos y resultados esperados
Cada caso de prueba se describe con los siguientes pasos y resultados esperados:

* Pasos: Una lista de pasos que se deben seguir para ejecutar la prueba.
* Resultados esperados: Los resultados esperados de la prueba.

## Casos de prueba
Los siguientes son los casos de prueba que se pueden implementar para la clase Integer en Java:

### Caso de prueba 1: Constructor
**Pasos:**
 1. Crear un nuevo objeto Integer con un valor de 10.
 2. Llamar al método `intValue()` en el objeto Integer.

**Resultados esperados:**
El método `intValue()` debe devolver el valor 10.

### Caso de prueba 2: Métodos equals() y hashCode()
**Pasos:**

1. Crear dos objetos Integer con el mismo valor.
2. Llamar al método `equals()` en los dos objetos Integer.
3. Llamar al método `hashCode()` en los dos objetos Integer.

**Resultados esperados:**
 - El método `equals()` debe devolver true.
 - Los métodos `hashCode()` deben devolver el mismo valor.

### Caso de prueba 3: Métodos compareTo() y compare()
**Pasos:**
1. Crear dos objetos Integer con valores diferentes.
2. Llamar al método `compareTo()` en los dos objetos Integer.
3. Llamar al método `compare()` en los dos objetos Integer.

**Resultados esperados:**
- El método `compareTo()` debe devolver un valor negativo si el primer objeto es menor que el segundo objeto, un valor positivo si el primer objeto es mayor que el segundo objeto, y 0 si los dos objetos tienen el mismo valor.
- El método `compare()` debe devolver un valor negativo si el primer objeto es menor que el segundo objeto, un valor positivo si el primer objeto es mayor que el segundo objeto, y 0 si los dos objetos tienen el mismo valor.

### Caso de prueba 4: Métodos toString() y toBinaryString()
**Pasos:**
1. Crear un objeto Integer con un valor de 10.
2. Llamar al método `toString()` en el objeto Integer.
3. Llamar al método `toBinaryString()` en el objeto Integer.

**Resultados esperados:**
- El método `toString()` debe devolver la cadena "10".
- El método `toBinaryString()` debe devolver la cadena "1010".
