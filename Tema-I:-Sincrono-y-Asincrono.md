# Síncrono vs Asíncrono se refiere a cuando tendrá lugar la respuesta:

* **Síncrono**: es frecuente emplear 'bloqueante' y 'síncrono' como sinónimos, dando a entender que toda la operación de entrada/salida se ejecuta de forma secuencial y, por tanto, debemos esperar a que se complete para procesar el resultado.

* **Asíncrono**: la finalización de la operación I/O se señaliza más tarde, mediante un mecanismo específico como por ejemplo un callback, una promesa o un evento, lo que hace posible que la respuesta sea procesada en diferido. Como se puede adivinar, su comportamiento es no bloqueante ya que la llamda I/O devuelve inmediatamente.


![cypress](https://images.squarespace-cdn.com/content/v1/56cdb491a3360cdd18de5e16/1517393483507-RZWIJ31DBGTTZOC7ME4J/ke17ZwdGBToddI8pDm48kJ-rYkGalEOqcNAhaG70T3NZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZamWLI2zvYWH8K3-s_4yszcp2ryTI0HqTOaaUohrI8PIuvXcN4rNK6fTQOMElqiIzRlLbunxP2vJRcvCQjRKaB4/sync_async_es.png?format=2500w)

Según la clasificación anterior, podemos tener operaciones **I/O** de tipo:

* Síncronas y Bloqueantes. Toda la operación se hace de una vez, bloqueando el flujo de ejecución:

1. > El thread es bloqueado mientras espera.
2. > La respuesta se procesa inmediatamente después de terminar la operación.

* Síncronas y No-Bloqueantes. Similar a la anterior pero usando alguna técnica de polling para evitar el bloqueo en la primera fase:

1. > La llamada devuelve inmediatamente, el thread no se bloquea. Se necesitarán sucesivos intentos hasta completar la operación.
2. > La respuesta se procesa inmediatamente después de terminar la operación.

* **Asíncronas y No-Bloqueantes:**
1. > La petición devuelve inmediatamente para evitar el bloqueo.
2. > Se envía una notificación una vez que la operación se ha completado. Es entonces cuando la función que procesará la respuesta (callback) se encola para ser ejecutada en algún momento en nuestra aplicación.

Ref: [Javascript Asincrono](https://lemoncode.net/lemoncode-blog/2018/1/29/javascript-asincrono)

Otro Ejemplo: 
![Example](https://www.toolsqa.com/wp-content/gallery/cypress/2_1-.png)