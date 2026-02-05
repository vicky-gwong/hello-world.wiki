<img width="751" height="873" alt="Diagrama Ev 1 drawio" src="https://github.com/user-attachments/assets/3c5e83cc-6e94-4f5e-af26-a0e2889dd16f" />

Descripción de Clases

** 1. Clase Main **
Es la clase controladora y el punto de entrada de la aplicación. Gestiona el flujo principal, el menú interactivo y la persistencia de datos en archivos de texto.
* Propósito: Orquestar la interacción entre el usuario y los modelos de datos, asegurando que la información se cargue al inicio y se guarde al finalizar.

* Variables: listaDoctores, listaPacientes, listaCitas.
  FORMATO: Constante que define el patrón de fecha y hora (dd/MM/yyyy HH:mm).

* Métodos:

cargarDatos(): Lee los archivos .txt en la carpeta db y reconstruye las listas de objetos.

guardarDatos(): Serializa la información de las listas y la escribe en los archivos correspondientes antes de cerrar el programa.

menu(): Despliega las opciones visuales para el usuario.

dentroDeHorarioLaboral(): Validación lógica para permitir citas solo de lunes a viernes entre 08:00 y 18:00.

**2. Clase Doctor**
Representa al personal médico dentro del sistema.

* Propósito: Almacenar y proveer la información básica de los doctores disponibles.
* Variables:

nombre: Almacena el nombre completo del doctor.

especialidad: Almacena el área médica a la que pertenece (ej. Pediatría, Cardiología).

** 3. Clase Pacientes **
Representa a los usuarios que solicitan los servicios médicos.

* Propósito: Gestionar la identificación de los pacientes registrados.

* Variables:

nombre: Nombre completo del paciente.

ID: Identificador único (alfanumérico) para el registro clínico.

** 4. Clase Citas **
Es la clase que vincula los elementos anteriores en un evento específico.

* Propósito: Registrar la relación entre un paciente, un doctor y un momento determinado (fecha y hora).

* Variables:

fecha: Cadena de texto con el momento de la cita.

doctor: Nombre o referencia del doctor asignado.

paciente: Nombre o referencia del paciente que agenda.

** 5. Clase Usuario **
Gestiona la seguridad básica de acceso al sistema.

* Propósito: Validar que solo personal autorizado (como el administrador) pueda ingresar al menú de opciones.

* Métodos:

esDatosValidos(user, pass): Compara las credenciales ingresadas con las definidas por defecto (Victoria / 1234).