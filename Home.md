🧾 Acerca de
IMCWebApp es una aplicación web desarrollada en Java EE cuyo propósito es calcular el Índice de Masa Corporal (IMC) de los usuarios y registrar su historial de mediciones. La arquitectura del sistema sigue el patrón MVC (Modelo-Vista-Controlador), empleando JSP para las vistas, servlets para el controlador, y clases Java para el modelo de datos.

El proyecto incorpora principios de diseño modernos, como separación de responsabilidades y uso de servicios RESTful a través del framework Jersey. El desarrollo fue estructurado con Maven y se desplegó sobre Apache Tomcat para pruebas funcionales.

🧩 Proyecto
La estructura del proyecto se organizó en tres capas:

Modelo (model/): Define las entidades Usuario, IMCRegistro y la lógica de cálculo y almacenamiento en memoria.

Controlador (controller/): Contiene los servlets LoginServlet, RegistroServlet, IMCServlet y GuardarIMCServlet.

Vista (webapp/): Incluye los archivos JSP login.jsp, registro.jsp, formulario.jsp, resultado.jsp, y historial.jsp.

Además, se implementó un servicio REST bajo /api/historial, con clases HistorialService e IMCApplication, aunque este endpoint no respondió durante las pruebas finales por causas técnicas que se encuentran documentadas en el informe.

📚 Guías
Requisitos para ejecutar el proyecto:

Instalar Apache NetBeans con soporte para Maven

Clonar el repositorio:

git clone https://github.com/RodrigoSM967/imc-webapp-javaee.git
Abrir el proyecto en NetBeans y ejecutar Clean & Build

Desplegar el .war generado en la carpeta target/ sobre Apache Tomcat

Acceder desde el navegador a:

http://localhost:8080/IMCWebApp/login.jsp
Credenciales de acceso (modo de prueba):

El usuario debe registrarse antes de iniciar sesión

El IMC puede calcularse tras login exitoso

El historial se guarda localmente y se muestra mediante JSP