# CONSTRUCTORES

En Python, un constructor es un método especial que se llama automáticamente cuando se crea un objeto de una clase. El constructor se utiliza para inicializar los atributos de un objeto con valores predeterminados.

El constructor se define en una clase utilizando el método "init". Este método toma como primer parámetro "self", que se refiere a la instancia del objeto, y luego puede tomar cualquier número de parámetros adicionales que se utilizarán para inicializar los atributos.

Por ejemplo, aquí hay una clase que define un constructor que toma dos parámetros y los asigna a los atributos "nombre" y "edad":

class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

Cuando creas un objeto de esta clase, Python automáticamente llama al constructor y pasa los valores proporcionados como argumentos:

persona1 = Persona("Juan", 30)
persona2 = Persona("María", 25)

En este ejemplo, se crean dos objetos de la clase Persona, "persona1" y "persona2", y se les asignan valores diferentes para los atributos "nombre" y "edad".

Como anteriormente se demostró se puede acceder a los atributos de un objeto utilizando la sintaxis "objeto.atributo". Por ejemplo:

print(persona1.nombre)
print(persona2.edad)

De esta manera se imprimirá "Juan" por el nombre de la persona 1 y "25" por la edad de la persona 2.

### BIBLIOGRAFÍA.

Matthes, E. (2015). Python Crash Course: A Hands-On, Project-Based Introduction to Programming. http://202.62.95.70:8080/jspui/handle/123456789/13318

Phillips, D. (2010). Python 3 Object Oriented Programming. https://www.amazon.com/Python-3-Object-Oriented-Programming/dp/1849511268

