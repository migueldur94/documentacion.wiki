Artemis es una versión que tiene el broker activemq

Instalación

Docker
Nombre imagen qoricode/activemq-artemis
Pasos:
1. Descargar la imagen
docker pull qoricode/activemq-artemis
2. Crear contenedor
run -d --name artemis -p 61617:61616 -p 8162:8161  qoricode/activemq-artemis
3. Iniciar el contenedor
docker start artemis

Usuario: artemis
Contraseña: simetraehcapa

Si en dado caso no se tiene una interfaz, se puede utilizar la terminal en docker
Pasos:
1. Ingresar al bash
docker exec -it artemis bash
2. Ver los comandos
./artemis queue
3. Ver estatus de las colas
./artemis queue stat

Cliente 
JAVA (maven)
Dependencia
`
<dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-activemq</artifactId>
</dependency>
`

