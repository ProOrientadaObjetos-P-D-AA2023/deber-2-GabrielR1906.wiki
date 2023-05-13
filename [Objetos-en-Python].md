# [Objetos en Python]
En Python, todo es un objeto, desde números y cadenas hasta funciones y clases. Un objeto es una instancia de una 
clase, que contiene datos y comportamiento.

Los objetos en Python tienen atributos y métodos. Los atributos son variables que contienen datos, mientras que los métodos son funciones que realizan operaciones en los datos.

Ejemplo:

    class Persona:
        def __init__(self, nombre, edad):
            self.nombre = nombre
            self.edad = edad
        
        def saludar(self):
            print("Hola, mi nombre es", self.nombre, "y tengo", self.edad, "años.")

    # Crear un objeto de la clase Persona
    juan = Persona("Juan", 25)

    # Acceder a los atributos del objeto
    print(juan.nombre)
    print(juan.edad)

    # Llamar a un método del objeto
    juan.saludar()

En este ejemplo, hemos creado una clase llamada Persona con dos atributos: nombre y edad, y un método llamado saludar.

Para crear un objeto de la clase Persona, hemos utilizado el constructor __init__, que toma dos parámetros: nombre y edad. Luego, hemos creado un objeto llamado juan con los valores "Juan" y 25 para sus atributos.

Para acceder a los atributos del objeto juan, hemos utilizado la notación de punto, que nos permite acceder a los atributos y métodos de un objeto. En este caso, hemos impreso los valores de los atributos nombre y edad.

Finalmente, hemos llamado al método saludar del objeto juan, que imprime un mensaje de saludo que contiene el nombre y la edad del objeto.