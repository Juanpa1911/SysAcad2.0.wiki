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

# CODE SMELLS Código que no cumple con las buenas prácticas del libro Código Limpio
 Una revisión al codigo del sysacad revelo que no cumple con ninguna de las buenas practicas de codigo limpio, se detallan a continuación:
## NO CUMPLE CON DRY
- Código duplicado en ambos archivos. `sube_actualizar_solicitud.asp` `sube_actualizar_solicitud2.asp` 
- Código repetido: `if session("logueado")<>"SI" then` en archivos `materiasExamen.asp, examenes.asp, fechasExamen.asp` 
- Manejo de credenciales **hardcodeado** ``` usr_req = "dsi\BoletoWS" pass_req = "*B0l3tO2022!" ``` 
- Estructura de tablas HTML: el tag `...
- ` similares se repite en varias parte del código. 
## NO CUMPLE CON KISS 
- En **aspJSON.asp** contiene la **funciónes demasiado complejas**: `Private Function CleanUpJSONstring(aj_originalstring)` `Public Sub loadJSON(inputsource)` 
- En **boletoEstudiantil.asp**: `if flag_tiempo_solicitud = 0 then`
## Variables con nombres poco descriptivos 
- ``` Set oJSON = New aspJSON Set oJSON2 = New aspJSON usr_req = "dsi\BoletoWS"` ``` 
## Comentarios redundantes 
- ``` ' Usuario y contraseña proporcionados por la facultad hacia el sistema de boleto estudiantil usr_req = "dsi\BoletoWS"` pass_req = "*B0l3tO2022!" ``` 
## Organización del código 
- **Falta de estructura modular**: el código no está organizado en módulos reutilizables ni tiene una estructura jerárquica clara. 
- **Dependencias implícitas**: falta de declaración explícita de las dependencias entre archivos. 
## Complejidad Ciclomática 
- La **complejidad ciclomática** mide la cantidad de rutas de ejecución independientes en un código, lo que indica su complejidad estructural. 
- https://keepcoding.io/blog/complejidad-ciclomatica-en-programacion/ 
- https://learn.microsoft.com/es-es/visualstudio/code-quality/code-metrics-cyclomatic-complexity?view=vs-2022 
- https://juncotic.com/complejidad-ciclomatica/ 
- |Nivel de Complejidad| Interpretación |Archivos Estimados | |--|--|--| | 1-4 |Código bien estructurado. Capacidad de testeo alta Costo y esfuerzo bajo |30-40% | | 5-10 |Código complejo |35-45% | | 11-20 |Código muy complejo |15-20% | | 21+ |No testeable |5-10% |
# 1.3 Extensiones a descargar en VScode
### Instalar Docker en el Visual
### Agregar en visual git graph (no es importante) y 
### plantUML (GENERA LOS DIAGRAMAS A TRAVES DE CODIGO)

### Elegir instalar entre Postman y Thunder Client 
(para hacer peticiones y consultas)(lo malo es que usa datos nuestros que están en la nube por lo que si no tenemos el internet no los vamos a poder instalar)
Instalar CodaLyze porque nos ayuda a detectar si el codigo esta limpio. Hace un cálculo de qué tan complejo es nuestro código
### Redis 
(no hace falta que tengamos un cliente para la base de datos)
### Todo Tree 
(me permite mostrar las tareas por hacer en una especie de árbol)}
# Como configurar y descargar PlantUML
# Configuración y Ejecución de PlantUML en Visual Studio Code

PlantUML es una popular herramienta de código abierto para crear diagramas UML y otros modelos visuales. Si eres desarrollador de software, es posible que desees utilizar PlantUML para crear diagramas en la documentación de tu código u otros escritos técnicos. Afortunadamente, con la ayuda de Visual Studio Code, configurar y ejecutar PlantUML es sencillo.

Aquí tienes una guía paso a paso para comenzar con PlantUML en Visual Studio Code:

## Paso 1: Instalar la Extensión PlantUML

El primer paso es instalar la extensión PlantUML en Visual Studio Code. Abre la barra lateral de Extensiones haciendo clic en el ícono de Extensiones en la barra lateral izquierda, o presionando `Ctrl+Shift+X` en Windows o `Cmd+Shift+X` en Mac. Busca PlantUML en el Marketplace de Extensiones, luego haz clic en "Instalar".
![image](https://github.com/user-attachments/assets/8f639888-2b3a-49a3-b314-12ba622576af)

## Paso 2: Configurar la Extensión PlantUML

A continuación, necesitarás configurar la extensión PlantUML. Abre la Configuración de VS Code haciendo clic en el ícono de engranaje en la esquina inferior izquierda de la ventana, o presionando `Ctrl+,` en Windows o `Cmd+,` en Mac. En la izquierda, haz clic en extensiones y abre las configuraciones de PlantUML. Luego desplázate hacia abajo hasta la opción Render y selecciona PlantUMLServer del menú desplegable, y dentro de la opción de servidor agrega la dirección oficial del servidor PlantUML.
![image](https://github.com/user-attachments/assets/342a46f2-8621-431c-8851-ab6d92d89ac9)
![image](https://github.com/user-attachments/assets/bd3325c1-d41e-4cb8-91a4-8bdef96611af)

## Paso 3: Crear un Archivo PlantUML

Ahora que tienes la extensión instalada y configurada, puedes crear tu primer archivo PlantUML. En el explorador de archivos de VS Code, crea un nuevo archivo con las extensiones "`.wsd` `.pu` `.puml` `.plantuml` `.iuml`". Esto asegurará que VS Code lo reconozca como un archivo PlantUML.

## Paso 4: Escribir el Código de tu Diagrama

En tu nuevo archivo PlantUML, puedes escribir el código de tu diagrama utilizando la sintaxis de PlantUML. Por ejemplo, podrías crear un diagrama de clases como este:

```
@startuml  
class Car {  
-make: string  
-model: string  
-year: int  
+start()  
+stop()  
}  
@enduml
```

## Paso 5: Previsualizar tu Diagrama

Para previsualizar tu diagrama PlantUML, abre la Paleta de Comandos presionando `Ctrl+Shift+P` en Windows o `Cmd+Shift+P` en Mac. Escribe "PlantUML" en la barra de búsqueda, luego selecciona "Preview Current Diagram" o simplemente haz clic derecho en el código y selecciona lo mismo. Esto abrirá una nueva pestaña en VS Code con tu diagrama renderizado como una imagen PNG.[^1]
![image](https://github.com/user-attachments/assets/aefe3a80-c4c6-4fd2-87f1-218030b1fbf8)

[^1]: Alt + D para previsualizar el diagrama
![image](https://github.com/user-attachments/assets/22ccd636-d83d-4baf-9db6-89760627e128)
## Paso 6: Exportar tu Diagrama

Una vez que estés satisfecho con tu diagrama, puedes exportarlo como un archivo de imagen. Abre la Paleta de Comandos nuevamente y selecciona "Export Current Diagram". Elige un formato de archivo (PNG, SVG o PDF), luego selecciona una carpeta de destino. Tu diagrama se guardará como un archivo de imagen en la carpeta seleccionada.

¡Eso es todo! Con estos sencillos pasos, puedes configurar y ejecutar PlantUML en Visual Studio Code para crear diagramas de aspecto profesional para la documentación de tu código y escritos técnicos.

