<img width="751" height="873" alt="Diagrama Ev 1 drawio" src="https://github.com/user-attachments/assets/3c5e83cc-6e94-4f5e-af26-a0e2889dd16f" />

# Proyecto

### Descripcion de Clases

#### 1. Clase Main
Es la clase controladora y el punto de entrada de la aplicacion. Gestiona el flujo principal, el menu interactivo y la persistencia de datos en archivos de texto.
* Proposito: Orquestar la interaccion entre el usuario y los modelos de datos, asegurando que la informacion se cargue al inicio y se guarde al finalizar.
* Variables:
    * listaDoctores, listaPacientes, listaCitas: Listas dinamicas (ArrayList) que almacenan los objetos en memoria durante la ejecucion.
    * FORMATO: Constante que define el patron de fecha y hora (dd/MM/yyyy HH:mm).
* Metodos:
    * cargarDatos(): Lee los archivos .txt en la carpeta db y reconstruye las listas de objetos.
    * guardarDatos(): Serializa la informacion de las listas y la escribe en los archivos correspondientes antes de cerrar el programa.
    * menu(): Despliega las opciones visuales para el usuario.
    * dentroDeHorarioLaboral(): Validacion logica para permitir citas solo de lunes a viernes entre 08:00 y 18:00.

#### 2. Clase Doctor
Representa al personal medico dentro del sistema.
* Proposito: Almacenar y proveer la informacion basica de los doctores disponibles.
* Variables:
    * nombre: Almacena el nombre completo del doctor.
    * especialidad: Almacena el area medica a la que pertenece.

#### 3. Clase Pacientes
Representa a los usuarios que solicitan los servicios medicos.
* Proposito: Gestionar la identificacion de los pacientes registrados.
* Variables:
    * nombre: Nombre completo del paciente.
    * ID: Identificador unico para el registro clinico.

#### 4. Clase Citas
Es la clase que vincula los elementos anteriores en un evento especifico.
* Proposito: Registrar la relacion entre un paciente, un doctor y un momento determinado.
* Variables:
    * fecha: Cadena de texto con el momento de la cita.
    * doctor: Nombre o referencia del doctor asignado.
    * paciente: Nombre o referencia del paciente que agenda.

#### 5. Clase Usuario
Gestiona la seguridad basica de acceso al sistema.
* Proposito: Validar que solo personal autorizado pueda ingresar al menu de opciones.
* Metodos:
    * esDatosValidos(user, pass): Compara las credenciales ingresadas con las definidas por defecto (Victoria / 1234).

---

### Diagrama de Flujo
(Inserta aqui la imagen de tu diagrama de flujo realizado en la Entrega 1)