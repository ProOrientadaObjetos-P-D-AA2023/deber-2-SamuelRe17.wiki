# OBJETOS EN PYTHON.

En Python, los objetos son instancias de una clase. Una clase define una plantilla para crear objetos y proporciona atributos y métodos que definen el comportamiento de esos objetos.

Para crear un objeto en Python, primero debes definir una clase. Una vez que hayas definido una clase, puedes crear objetos a partir de ella. Puedes crear múltiples objetos a partir de una misma clase, cada uno con sus propios valores de atributos.

Para crear un objeto, utiliza la sintaxis "NombreDeLaClase()" y almacena el objeto en una variable. Por ejemplo:

class MiClase:
    def __init__(self, valor):
        self.valor = valor

mi_objeto = MiClase(10)

En este ejemplo, la clase MiClase tiene un constructor que toma un valor y lo asigna a un atributo llamado "valor". Luego, se crea un objeto de la clase MiClase con un valor de 42 y se almacena en la variable "mi_objeto".

Puedes acceder a los atributos de un objeto utilizando la sintaxis "objeto.atributo". Por ejemplo:

De esta manera se imprimirá "10" a la hora de la ejecución.

### BIBLIOGRAFÍA.

Phillips, D. (2010). Python 3 Object Oriented Programming. https://www.amazon.com/Python-3-Object-Oriented-Programming/dp/1849511268

Matthes, E. (2015). Python Crash Course: A Hands-On, Project-Based Introduction to Programming. http://202.62.95.70:8080/jspui/handle/123456789/13318