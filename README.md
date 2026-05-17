# FIGURA.O2
Rectangulo y triangulo
"""Crea una clase abstracta Figura con dos métodos abstractos:
 calcular_area() y calcular_perimetro(). Crea dos subclases:
 Rectangulo (base, altura) y Triangulo (base, altura, lado_a, lado_b, lado_c).
 Cada subclase hereda de Figura e implementa ambos métodos con sus fórmulas.
 Instancia una figura de cada tipo y llama todos sus métodos."""


from abc import ABC, abstractmethod

class Figura(ABC):
    def __init__(self, nombre):
        self.nombre = nombre

    def Mostrar_Nombre(self):
        return self.nombre


    @abstractmethod
    def Calcular_area(self):
        pass
    @abstractmethod
    def Calcular_perimetro(self):
        pass

class Rectangulo(Figura):
    def __init__(self, base, altura):
        super().__init__("Rectangulo")
        self.base = base
        self.altura = altura


    def Calcular_area(self):
        return self.base * self.altura

    def Calcular_perimetro(self):
        return 2 * (self.base + self.altura)

class Triangulo(Figura):
    def __init__(self, base, altura, lado_a, lado_b, lado_c):
        super().__init__("Triangulo")
        self.base = base
        self.altura = altura
        self.lado_a = lado_a
        self.lado_b = lado_b
        self.lado_c = lado_c
    def Calcular_area(self):
        return  (self.base * self.altura)  / 2

    def Calcular_perimetro(self):
        return self.lado_a + self.lado_b + self.lado_c



Rectangulo1 = Rectangulo(4, 5)

Triangulo1 = Triangulo(6, 4, 7, 8, 9)

    # Rectangulo

    print("\n--- RECTANGULO ---")

    print("Nombre:", Rectangulo1.Mostrar_Nombre())

    print("Area:", Rectangulo1.Calcular_area())

    print("Perimetro:", Rectangulo1.Calcular_perimetro())

    # Triangulo

    print("\n--- TRIANGULO ---")

    print("Nombre:", Triangulo1.Mostrar_Nombre())

    print("Area:", Triangulo1.Calcular_area())

    print("Perimetro:", Triangulo1.Calcular_perimetro())
        





