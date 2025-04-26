# 1. Buenas practicas de codigo limpio
### **DRY – Don’t Repeat Yourself**

👉 _No te repitas_

- **Evita duplicar código**. Si copias y pegas, probablemente deberías extraer ese código en una función o clase reutilizable.

📌 **Ejemplo malo**:
```
python
CopiarEditar
area_cuadro = 5 * 5
area_otro_cuadro = 10 * 10
```
📌 Ejemplo bueno:
```
python
CopiarEditar
def calcular_area_cuadro(lado):
    return lado * lado

area1 = calcular_area_cuadro(5)
area2 = calcular_area_cuadro(10) 
```
### **KISS – Keep It Simple, Stupid**

👉 _Mantenlo simple_

- No compliques más de lo necesario. Usa soluciones claras y directas. Evitá la sobreingeniería.

📌 **Ejemplo malo**:
```
python
CopiarEditar
def sumar(a, b):
    resultado = []
    resultado.append(a + b)
    return resultado[0]
```
📌 **Ejemplo bueno**:
```
python
CopiarEditar
def sumar(a, b):
    return a + b
```
### **YAGNI – You Aren’t Gonna Need It**

👉 _No lo vas a necesitar (aún)_

- No programes funcionalidades que _podrías_ usar en el futuro, si aún no las necesitás.
📌 **Ejemplo malo**:
```
python
CopiarEditar
# Preparando función para guardar en base de datos... aunque solo vamos a imprimir.
def guardar_datos_en_bd(dato):
    # Conexión a la base de datos, etc...
    pass
```
📌 Ejemplo bueno:
```
python
CopiarEditar
print("Dato:", dato)
# Más adelante, si de verdad necesitás guardarlo, lo implementás.
```
### **SOLID – Principios para diseño orientado a objetos**

**S – Single Responsibility Principle (SRP)**

👉 Cada clase debe tener **una única responsabilidad**.

📌 Una clase no debe mezclar, por ejemplo, lógica de negocio con guardado en base de datos.

**O – Open/Closed Principle (OCP)**

👉 Abierto para extensión, cerrado para modificación.

📌 Deberías poder agregar funcionalidades sin modificar el código existente.

**L – Liskov Substitution Principle (LSP)**

👉 Las subclases deben poder reemplazar a sus clases padre **sin alterar el comportamiento** esperado.

📌 Si una función espera una clase base, debería funcionar con cualquier subclase.

**I – Interface Segregation Principle (ISP)**

👉 No fuerces a una clase a implementar métodos que no necesita.

📌 Mejor interfaces pequeñas y específicas que una gigante con métodos inútiles.

**D – Dependency Inversion Principle (DIP)**

👉 Las clases deben depender de **abstracciones**, no de implementaciones concretas.

📌 Permite cambiar componentes sin romper todo el sistema.