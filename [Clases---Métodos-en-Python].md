# [Clases - Métodos en Python]



Las clases son estructuras de programación que permiten encapsular datos y funcionalidades

relacionadas. Los métodos son funciones que se definen dentro de una clase y se utilizan para 

realizar operaciones específicas en los datos encapsulados.


Ejemplo:

    class Carro:

        def __init__(self, marca, modelo, color):
            self.marca = marca
            self.modelo = modelo
            self.color = color
            self.velocidad = 0
        
        def acelerar(self, incremento):
            self.velocidad += incremento
        
        def frenar(self, decremento):
            self.velocidad -= decremento
        
        def get_velocidad(self):
            return self.velocidad


En este ejemplo, se hacreado la clase Carro que tiene 4 atributos: marca,

modelo, color y velocidad. Además, hemos definido tres métodos: acelerar, 

frenar y get_velocidad.



El método __init__ es un método especial en Python que se llama constructor. 

Este método se llama automáticamente cuando se crea un objeto de la clase. En 

este caso, el constructor inicializa los atributos marca, modelo, color y velocidad 

con los valores que se le pasan como parámetros.



El método acelerar incrementa la velocidad del carro en un valor dado. El método 

frenar decrementa la velocidad del carro en un valor dado. El método get_velocidad 

devuelve la velocidad actual del carro.
 


Para crear un objeto de la clase Carro, podemos hacer lo siguiente:

    mi_carro = Carro("Renault", "Duster", "rojo")


Con esto, hemos creado un objeto de la clase Coche con los valores de marca, modelo y color dados. 
