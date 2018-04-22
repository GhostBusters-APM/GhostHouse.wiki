# Tutorial para regenerar pantalla de unity en la aplicacion

El tutorial que se ha seguido está en este [link](https://medium.com/@davidbeloosesky/embedded-unity-within-android-app-7061f4f473a)

El proyecto unity está ya configurado en su mayor parte, para exportarlo es preciso realizar los siguientes pasos

1-En el apartado de build settings marcar en android el botón Export Project y exportar en la ruta /Output dentro del proyecto

2-Tal cual dice el apartado 4 y 5 del tutorial comentar en el manifest las lineas indicadas y en el gradle realizar el cambio de application a library, a mayores en el gradle borrar el applicationId porque las librerías no pueden tener id.

3-Construir el proyecto de unity y copiar el .aar reemplazando por el que hay en el proyecto actual
