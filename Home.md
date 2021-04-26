Kendall Tenorio Chévez

# Introducción


    Con el objetivo que conozcan a nivel práctico una de las tendencias de comunicación entre aplicación y la base de datos, se expone a los estudiantes un reto de crear un RESTful API con PostgreSQL. 
1. Debe de crear una base de datos, esto es a gusto del grupo, pero debe tener los siguientes requisitos 
    • Debe tener 3 tablas (Estudiante, Carrera, Cita de matrícula). Para la tabla estudiante tener los campos: idEstudiante, Nombre, Apellidos, fechaNacimiento, Telefono, correoElectrónico. Para la tabla Carrera los campos son; idCarrera, Carrera, y para la tabla CitaMatricula los campos son: idCita, idEstudiante, idCarrera, Cita(datetime), TiempoSesión
    •  Debidamente relacionados (PK, FK)
    •  Debidamente “tipado” es decir, uso correcto de los tipos de datos (Date, Datetime, Int, Varchar).
      
      2.  Debe ser bajo ambiente Linux (Ubuntu)
3. Usar NodeJs y Express
      4. Deben crear el CRUD
5. Generar un archivo de pruebas con el uso del api, esto es para facilitar la revisión. Se recomienda usar CURL para: 
    • Un insert para cada tabla, para un total de 3  
    • Un update para la tabla cita de matrícula  
    • Un delete para la tabla cita de matrícula  
    • Un select que devuelva la información de los estudiantes con su cita de matrícula:  idEstudiante, Nombre completo, Correo electrónico, Carrera, Fecha y hora de cita y Tiempo de Sesión 

# Instalación para crear la api
	Primeramente debe seleccionar una editor de texto y abrir una terminal para crear un proyecto nuevo de NodeJS entonces escribe el siguiente comando:
	npm init -y
Despues de crear el proyecto importa los siguientes librerias que son express , postgresql y nodemon: 
	npm i express pg	(express y postgresql)
	npm i nodemon -D        (nodemon)
	
# Insttalación Postgresql
	Para instalar postgresql primeramente actualizar la maquina en la que esta trabajando pero este caso que es linux sigue con estos comandos:
	sudo apt update
	sudo apt install postgresql postgresql-contrib

# Script de la base de datos

CREATE DATABASE tarea3;

CREATE TABLE carrera(
 idCarrera SERIAL NOT NULL PRIMARY KEY,
 carrera VARCHAR(100)
);

INSERT INTO carrera(carrera) VALUES
('Ingeniería en Computación');
INSERT INTO carrera(carrera) VALUES
('Ingeniería Electrónica');
INSERT INTO carrera(carrera) VALUES
('Ingeniería en Producción Industrial');

CREATE TABLE estudiante(
    idEstudiante SERIAL NOT NULL PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellidos VARCHAR(50) NOT NULL,
    fechaNacimiento DATE NOT NULL,
    telefono VARCHAR(50) NOT NULL,
    correoElectronico VARCHAR(50) NOT NULL
);

INSERT INTO estudiante(nombre,apellidos,fechaNacimiento,telefono,correoElectronico) VALUES
('Joao','Gudiño Coward','1997/04/24','12345678','joao@hotmail.com');
INSERT INTO estudiante(nombre,apellidos,fechaNacimiento,telefono,correoElectronico) VALUES
('Kendall','Tenorio Chevez','1997/12/18','87654321','kendall@hotmail.com');
INSERT INTO estudiante(nombre,apellidos,fechaNacimiento,telefono,correoElectronico) VALUES
('Ean','Silva Diaz','1996/03/29','98765433','ean@hotmail.com');

CREATE TABLE citaMatricula(
    idCita SERIAL NOT NULL PRIMARY KEY
    idEstudiante INT NOT NULL,
    idCarrera INT NOT NULL,
    cita TIMESTAMP NOT NULL,
    tiempoSesion INT NOT NULL, -- minutos de la sesion
    FOREIGN KEY (idEstudiante) REFERENCES estudiante(idEstudiante),
    FOREIGN KEY (idCarrera) REFERENCES carrera(idCarrera)
);
INSERT INTO citaMatricula(idEstudiante,idCarrera,cita,tiempoSesion) VALUES
(1,1,'2021/04/19 09:30:00',60);
INSERT INTO citaMatricula(idEstudiante,idCarrera,cita,tiempoSesion) VALUES
(2,2,'2021/04/19 10:00:00',60);
INSERT INTO citaMatricula(idEstudiante,idCarrera,cita,tiempoSesion) VALUES
(3,3,'2021/04/19 10:30:00',60);


