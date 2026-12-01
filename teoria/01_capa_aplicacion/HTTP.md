# HTTP

## Lista de reproducción de HTTP de la cátedra
https://www.youtube.com/playlist?list=PLWRFVCdbvpAksjCF-A30QnloGYi784LA7

## Ejemplos prácticos 

El campo de Host: dominio sirve para que en un mismo servidor (con una única IP) se puedan alojar varios sitios web. El servidor web puede diferenciar a qué sitio web se está accediendo a partir del valor del campo Host: dominio.


## Códigos de respuestas HTTP
- **HTTP/<version> 200 OK**: La solicitud se ha procesado correctamente.
- **HTTP/<version> 301 Moved Permanently**: El recurso solicitado ha sido movido permanentemente a una nueva ubicación (indicada en la cabecera `Location`).
- **HTTP/<version> 302 Found**: Redirección temporal a la URL de `Location`.
- **HTTP/<version> 304 Not Modified**: Respuesta a un GET condicional (`If-Modified-Since`): el recurso no cambió y el cliente usa su copia en caché.
- **HTTP/<version> 400 Bad Request**: La solicitud no se pudo entender debido a un error de sintaxis.
- **HTTP/<version> 403 Forbidden**: El servidor entiende la solicitud, pero se niega a cumplirla.
- **HTTP/<version> 404 Not Found**: El recurso solicitado no se encontró en el servidor.
- **HTTP/<version> 405 Method Not Allowed**: El método de solicitud utilizado no está permitido para el recurso solicitado.
- **HTTP/<version> 500 Internal Server Error**: Error interno del servidor al procesar la solicitud.
- **HTTP/<version> 501 Not Implemented**: El método de solicitud utilizado no está implementado por el servidor.




