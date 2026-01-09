# UML - PRÁCTICA 1 – Introducción a UML y POO
## 1. UML Inicial
### Código [Clase Pedido]
```java
    @startuml
    title Ejemplo sencillo - Pedido

    enum EstadoPedido {
    PENDIENTE
    EN_PROCESO
    ENVIADO
    }

    class Pedido {
    - numero : int
    - estado : EstadoPedido
    - productos : List<Producto>
    + Pedido(numero:int)
    + agregarProducto(p:Producto) : void
    + calcularTotal() : double
    + getNumero() : int
    + getEstado() : EstadoPedido
    + setEstado(estado:EstadoPedido) : void
    }

    class Producto {
    - nombre : String
    - precio : double
    + Producto(nombre:String, precio:double)
    + getNombre() : String
    + getPrecio() : double
    }

    Pedido "1" *-- "0..*" Producto : productos
    Pedido ..> EstadoPedido : usa

    @enduml
```  
### Diagrama UML
![UML - Pedido](pedidoUML.jpg)  
