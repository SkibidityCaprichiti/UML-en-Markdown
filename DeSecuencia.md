@startuml

participant Main
participant Producto
participant CalculadoraIVA

Main -> Producto : crear Producto(nombre, precio)
Main -> Producto : getPrecioBase()
Producto --> Main : precioBase

Main -> CalculadoraIVA : calcularPrecioFinal(precioBase)
CalculadoraIVA --> Main : precioFinal

@enduml
