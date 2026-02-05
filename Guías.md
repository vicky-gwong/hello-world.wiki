# Guias del Sistema

### 1. Configuracion
* Requisitos: Tener instalado Java JDK 17 o superior.
* Clonacion: Copiar la URL del repositorio y ejecutar el comando git clone.
* IDE: Abrir la carpeta del proyecto en IntelliJ IDEA y permitir la carga de dependencias.

---

### 2. Ejecucion
1. Localizar el archivo src/Main.java en el explorador de proyectos.
2. Hacer clic derecho sobre el archivo y seleccionar Run 'Main'.
3. Credenciales de acceso:
   - Usuario: Victoria
   - Contrasena: 1234
4. Nota: El sistema gestiona la persistencia de datos automaticamente en la carpeta db/.

---

### 3. Crear el JAR Ejecutable (FAT JAR)
Para generar el archivo portable desde IntelliJ IDEA:
1. Ir a File > Project Structure > Artifacts.
2. Hacer clic en el icono + (Add) > JAR > From modules with dependencies.
3. En el campo Main Class, seleccionar la clase Main del proyecto.
4. Presionar OK para confirmar la configuracion.
5. En la barra de menu superior, ir a Build > Build Artifacts... > Build.
6. El archivo ejecutable se generara en la ruta: out/artifacts/.

---

### 4. Ejecutar mediante terminal
Una vez generado el JAR, se puede ejecutar desde la consola con el comando:
java -jar NombreDelArchivo.jar