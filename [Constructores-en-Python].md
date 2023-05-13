# [Constructores en Python]
En Python, los constructores son métodos especiales que se utilizan para inicializar los objetos de una clase. El constructor se llama automáticamente cuando se crea un objeto de la clase y se utiliza para asignar valores iniciales a los atributos del objeto.


En Python, el constructor se llama __init__. Este es un método especial que toma self como primer parámetro y cualquier otro parámetro que se desee inicializar. El parámetro self se refiere al objeto que se está creando y se utiliza para acceder a los atributos y métodos de la clase

Ejemplo:

    class Persona:
        def __init__(self, nombre, edad):
            self.nombre = nombre
            self.edad = edad
    
        def saludar(self):
            print("Hola, mi nombre es", self.nombre, "y tengo", self.edad, "años.")

    # Crear un objeto de la clase Persona
    Gabriel = Persona("Gabriel", 25)

    # Acceder a los atributos del objeto
    print(Gabriel.nombre)
    print(Gabriel.edad)

    # Llamar a un método del objeto
    Gabriel.saludar()

En este ejemplo, la clase Persona tiene un constructor que toma dos parámetros: nombre y edad. En el constructor, los valores de nombre y edad se asignan a los atributos del objeto self.nombre y self.edad.

Cuando se crea un objeto de la clase Persona utilizando Gabriel = Persona("Gabriel", 25), el constructor __init__ se llama automáticamente y los valores "Gabriel" y 25 se pasan como argumentos a nombre y edad, respectivamente.

Después de crear el objeto Gabriel, se puede acceder a sus atributos utilizando la notación de punto, como Gabriel.nombre y Gabriel.edad. Además, se puede llamar a los métodos de la clase utilizando el objeto, como Gabriel.saludar().