Bienvenidos a la Aplicación de IMC Wiki

Se creará una aplicación web utilizando Java EE, el servidor de aplicaciones GlassFish y un manejador de base de datos para darle persistencia a información, bajo el patrón de diseño Model-View-Controller aplicando los conocimientos adquiridos de Java Enterprise Edition para aplicaciones web, Spring Framework MVC y RESTful Web Services.

Diseño de la Base de Datos:

•	Tabla de usuarios

CREATE TABLE usuarios (
    id usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR (100) NOT NULL,
    usuario VARCHAR (50) UNIQUE NOT NULL,
    contraseña VARCHAR (255) NOT NULL,
    edad INT CHECK (edad > 0),
    sexo ENUM ('M', 'F', 'Otro'),
    estatura DECIMAL (4,2) CHECK (estatura > 0), -- En metros (ej. 1.75)
    peso DECIMAL (5,2) CHECK (peso > 0) -- En kg (ej. 70.5)
);

•	Tabla de registros de IMC

CREATE TABLE registros imc (
    Id registro INT AUTO_INCREMENT PRIMARY KEY,
    Id usuario INT NOT NULL,
    Fecha registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    peso DECIMAL (5,2) CHECK (peso > 0),
    imc DECIMAL (5,2) CHECK (imc > 0),
    FOREIGN KEY (id usuario) REFERENCES usuarios (id usuario) ON DELETE CASCADE
);


