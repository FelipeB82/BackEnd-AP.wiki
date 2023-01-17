# **Portfolio Personal (Back End)**
Esta es la wiki de la parte de backend del proyecto integrador de Argentina Programa, para ver la wiki del frontend dirígete al siguiente enlace [https://github.com/FelipeB82/FrontEnd-AP/wiki .](https://github.com/FelipeB82/FrontEnd-AP/wiki)

## Objetivos
Como se dijo en la wiki del frontend, el objetivo es crear un portfolio personal utilizando lo aprendido durante el cursado. El objetivo del backend es almacenar y gestionar de manera correcta los datos que se mostrarán el el front end.

## Tecnologías utilizadas en el backend
Para el backend se utilizó Springboot como framework, que incluye a JAVA como lenguaje de programación y componentes como Spring JPA, Spring Web. Se utilizó lombok para la generación de codigo e Hibernate (ambos incluidos con Springboot). También se incluyó Spring Security para el manejo de la seguridad en el servidor y la librería Auth0 para manejar Jason Web Tokens (JWT). Para el manejo de la base de datos se utilizo MySQL con herramientas como workbench y phpmyadmin.
El servicio se alojó en la plataforma [Render](www.render.com) y para la base de datos se utilizó [Clever Cloud](https://www.clever-cloud.com/).

## Caracteristicas del backend
Los endpoints permiten realizar las operaciones CRUD sobre cada elemento del portfolio (estudios, habilidades, experiencias laborales, proyectos, personas) así como también autenticar al usuario.
La mayoría de los endpoints son accesibles solo con token de seguridad (jwt).
Los datos son validados al cargarse o modificarse nuevamente en el backend.


