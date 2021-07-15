# Consulta Interfaces

## Interfaces en Java
  Interface es sintácticamente similar a una clase abstracta en que se pueden especificar uno o más métodos sin un cuerpo ({}). La clase debe implementar estos métodos para definir la acción. La interfaz luego especifica qué hacer, pero no cómo hacerlo. Una vez definida la interfaz, cualquier número de clases puede implementarla. Además, la clase puede implementar cualquier número de interfaces. Para implementar una interfaz, la clase debe proporcionar el cuerpo implementación de los métodos descritos por la interfaz. Cada clase es libre de decidir sobre sus propios detalles de implementación. Dos clases pueden implementar la misma interfaz de diferentes formas, pero cada clase admite el mismo conjunto de métodos. Por lo tanto, el código que conoce la interfaz puede usar objetos de cualquier clase porque tiene la misma interfaz que esos objetos.

## Implementación de interface
 Una vez que se ha definido una interfaz, una o más clases pueden implementar esa interfaz. Para implementar una interfaz, incluya la cláusula  en una definición de clase y luego cree los métodos requeridos por la interfaz. La forma general de una clase que incluye la cláusula de implements se ve así:
