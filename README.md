Informe de Práctica N.º 1

Tarea autónoma semana 1: Crear y personalizar dos servidores web con Nginx usando Docker

&#x20;Datos del estudiante

Nombre: Anthony Sagbay

Carrera: Desarrollo de Software

Asignatura: Contenedores y Virtualización

Semana: 1

Tema: Despliegue de servidores web con Nginx usando Docker

&#x20;Objetivo de la práctica



Desplegar dos servidores web utilizando contenedores Docker con la imagen de Nginx, personalizando el archivo index.html en cada contenedor para mostrar información institucional y personal del estudiante.



🛠️ Herramientas utilizadas

Docker Desktop

Imagen oficial de Nginx

Terminal (CMD / PowerShell)

Editor de texto (nano / bloc de notas / vi)

Navegador web

&#x20;Desarrollo de la práctica

1\. Creación del primer contenedor (nginx1)



Se ejecutó el siguiente comando para crear el primer servidor web:



docker run -d --name nginx1 -p 8089:80 nginx



&#x20;Este contenedor expone el puerto 8089.



2\. Creación del segundo contenedor (nginx2)

docker run -d --name nginx2 -p 8090:80 nginx



&#x20;Este contenedor expone el puerto 8090.



3\. Copia del archivo index.html desde nginx1

docker cp nginx1:/usr/share/nginx/html/index.html ./index1.html

4\. Edición del archivo index1.html (Servidor institucional)



Se modificó el archivo para incluir información institucional:



<h1>Instituto Tecnológico</h1>

<p>Bienvenidos al servidor web institucional</p>

<p>Curso: Contenedores y Virtualización</p>

<p>Docente: (nombre del docente)</p>

<p>Estudiante: Anthony Sagbay</p>

5\. Copia del archivo editado al contenedor nginx1

docker cp index1.html nginx1:/usr/share/nginx/html/index.html

6\. Personalización del segundo servidor (nginx2)



Se repitió el proceso para el segundo contenedor.



Copia del archivo:

docker cp nginx2:/usr/share/nginx/html/index.html ./index2.html

Edición del archivo index2.html (Información personal):

<h1>Información Personal</h1>

<p>Nombre: Anthony Sagbay</p>

<p>Edad: 20 años</p>

<p>Carrera: Desarrollo de Software</p>

<p>Intereses: Programación, IoT, Docker, Linux</p>

Copia al contenedor:

docker cp index2.html nginx2:/usr/share/nginx/html/index.html

&#x20;Resultados obtenidos

Servidor 1 disponible en:

&#x20;http://localhost:8089

Servidor 2 disponible en:

&#x20;http://localhost:8090



&#x20;Cada servidor muestra contenido diferente según su configuración.



&#x20;Evidencias de la práctica

🔹 Contenedor en ejecución



🔹 Servidor institucional



🔹 Servidor personal



&#x20;Audio explicativo



Se adjunta un archivo de audio de 60 segundos donde explico lo aprendido en la práctica.



&#x20;Archivo: explicacion\_practica1.mp3



&#x20;Aprendizaje obtenido



En esta práctica aprendí a utilizar Docker para crear y gestionar contenedores con Nginx, así como a modificar archivos internos dentro de los contenedores. También comprendí cómo funcionan los puertos para exponer servicios web y cómo personalizar servidores independientes en un mismo sistema.



&#x20;Conclusión



Docker facilita la creación de entornos aislados para servidores web. Con esta práctica se logró desplegar dos servidores Nginx personalizados, lo que refuerza el conocimiento en virtualización, contenedores y administración básica de servicios web.

