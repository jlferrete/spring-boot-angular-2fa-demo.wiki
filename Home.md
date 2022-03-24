# Píldora de Docker
> Breves nociones sobre Docker y cómo podemos utilizarlo.

## Índice de contenidos
1. [¿Qué es Docker? ¿Para qué se utiliza?](#id1)
2. [¿Por qué Docker y por qué CI/CD?](#id2)
3. [Diferencias entre contenedor y máquina virtual](#id3)
4. [¿Qué beneficios tiene esto?](#id4)
5. [Imágenes de Docker](#id5)
6. [DockerFiles](#id6)
7. [Volúmenes](#id7)

## ¿Qué es Docker? ¿Para qué se utiliza?<a name="id1"></a>
>Docker es una plataforma de **contenedores** para ejecutar aplicaciones de forma aislada y eficiente.

El concepto de **"Contenedor"** no es algo novedoso, viene heredado de Linux. Para que lo entiendas, piensa en un contenedor de los que se cargan en los barcos. Es algo auto contenido en sí, que se puede llevar de un lado a otro de forma independiente, es portable.

## ¿Por qué Docker y por qué CI/CD?<a name="id2"></a>

* Retorno de la inversión
* Más velocidad
* Aislamiento y seguridad
* Facilita el despliegue de aplicaciones al entorno de producción
* Facilita el testing
* Menos espacio de almacenamiento para diferentes sistemas operativos
* Menos costes para los tests
* Posibilidad de probar distintas opciones en segundos (cambio de versión de tomcat, java, PHP...)
* Portabilidad. Cualquier proyecto se podría pasar a un equipo de trabajo o a un cliente con solo copiar el "docker-compose"
* No hay variaciones

## Diferencias entre contenedor y máquina virtual<a name="id3"></a>

Un contenedor es más ligero, ya que mientras que a una máquina virtual necesitas instalarle un sistema operativo para funcionar, un contenedor de Docker funciona utilizando el sistema operativo que tiene la máquina en la que se ejecuta el contenedor.

![Docker vs Maquina Virtual](https://imgur.com/ZnCTrnl.jpg)

## ¿Qué beneficios tiene esto?<a name="id4"></a>

Docker es una herramienta que facilita a desarrolladores, testers, administradores de sistemas... el trabajo con los entornos en sí donde se ejecutan las aplicaciones software, los procesos de despliegue, etc.

* Para un desarrollador, el uso de Docker hace que puedan centrarse en desarrollar su código. No tiene que preocuparse de si dicho código funcionará en la máquina en la que se ejecutará.
* Para el testing, es muy bueno, en concreto para tener entornos de pruebas. Es muy sencillo crear y borrar un contenedor. Además de que son muy ligeros. Podemos ejecutar varios contenedores en una misma máquina (donde dicho contenedor tendría el entorno de nuestra aplicación: base de datos, servidor, librerías…).
* Los contenedores son más ligeros que las máquinas virtuales, se reduce el número de máquinas necesarias para tener un entorno.
* Y lo que es mejor, Docker es open source.

## Imágenes de Docker

Las imágenes de Docker son esencialmente una instantánea de un contenedor. Las imágenes se crean con el comando build, que crean un contenedor cuando se inicia con run. Una vez creada una imagen, se pueden almacenar en el [Hub Docker](https://hub.docker.com/). 

## DockerFiles

Un Dockerfile es un archivo de texto plano que contiene una serie de instrucciones necesarias para crear una imagen.

## Volúmenes

Es la manera predefinida para almacenar los ficheros establecidos de un contenedor, usará el espacio de nuestro equipo.

Ventajas de usar volúmenes:
1. En caso de borrado del contenedor, la información no se pierde.
2. Se pueden compartir los archivos con otros contenedores en tiempo real.
3. Simplifica el backup de esos archivos

![Volumenes en Docker](https://imgur.com/NJ8XELp.jpg)
 