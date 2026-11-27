# IPv6
## Introducción
Este protocolo viene a dar solución a lo que IPv4 no podía cubrir, principalmente el agotamiento de direcciones IP. IPv6 utiliza direcciones de 128 bits, lo que permite una cantidad prácticamente ilimitada de direcciones únicas. Además, IPv6 introduce mejoras en la eficiencia del enrutamiento y la seguridad, así como soporte nativo para la autoconfiguración de dispositivos y la movilidad.

## Formato de cabecera IPv6 (40 bytes)
### Ver. (4 bits)
Indica la versión del protocolo IP. Para IPv6, este campo siempre tiene el valor 6.

### TrafficClass (8 bits)
Indica la prioridad del paquete y se utiliza para la calidad de servicio (QoS). Este campo permite a los routers y switches priorizar ciertos tipos de tráfico, como voz o video, sobre otros tipos de tráfico menos sensibles a la latencia.

### FlowLabel (20 bits)
Indica un identificador de flujo que permite a los routers y switches tratar paquetes de un mismo flujo de manera especial, manteniendo la ordenación y el tiempo de vida. No suele usarse habitualmente, pero puede ser útil en aplicaciones que requieren un tratamiento especial de ciertos flujos de datos, como videoconferencias o transmisiones en tiempo real.

### PayloadLength (16 bits)
Indica la longitud del payload del paquete IPv6, excluyendo la cabecera.

### NextHeader (8 bits)
Indica el tipo de protocolo que sigue inmediatamente después de la cabecera IPv6.

### HopLimit (8 bits)
Indica el número máximo de saltos (hops) que puede realizar el paquete antes de ser descartado.

### SourceAddress (128 bits)
Indica la dirección IP del origen del paquete. Por ejemplo: 
```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

### DestinationAddress (128 bits)
Indica la dirección IP del destino del paquete. Por ejemplo:
```
2001:0db8:85a3:0000:0000:8a2e:0370:7354
```

## Direcciones IPv6
- Tienen 128 bits.
- Unicast: separadas en red, subred y host.
- No hay clases de direcciones
- No se utilizan las máscaras por ser muy extensas, por lo que sólo se utiliza longitud de prefijo
- No hay más broadcast

### Son hexadecimales en grupos de 16 bits separadas por ":"
- `nnnn:nnnn:nnnn:ssss:hhhh:hhhh:hhhh:hhhh/pfxlen`
- Se recomienda que la parte de host siempre sea al menos 64 bits

- Los ceros al inicio de cada grupo se pueden omitir por ejemplo: `2001:0db8:85a3:0000:0000:8a2e:0370:7334` se puede escribir como `2001:db8:85a3::8a2e:370:7334`

- Los grupos de ceros consecutivos se pueden reemplazar por "::" **una sola vez en la dirección**. Por ejemplo: `2001:0db8:0000:0000:0000:0000:0000:0001` se puede escribir como `2001:db8::1`. o `2001:0db8:0000:4f53:0000:0000:0000:0001` se puede escribir como `2001:db8::4f53:0:0:0:1`. o `2001:db8:0:4f53::1`.

- Los puertos en IPv6 se representan casi de la misma manera que en IPv4, pero se separan con corchetes y dos puntos. Por ejemplo: `[2001:db8::1]:80` representa la dirección IPv6 `2001:db8::1` en el puerto 80. 


### Clasificaciones de IPv6:
- Global Unicast: direcciones públicas y únicas en Internet.
- Site-Local: direcciones válidas solo dentro de un sitio o red privada. (No se usan por ser difíciles de implementar y no se recomienda su uso)
- Unique Local: direcciones privadas, similares a las direcciones IPv4 privadas.
- Multicast: direcciones que permiten enviar paquetes a múltiples destinos simultáneamente.
- IPv4-mapped: direcciones que permiten la coexistencia de IPv4 e IPv6 en la misma red.
- IPv4-compatible: direcciones que permiten la compatibilidad con IPv4 en redes IPv6.
- Loopback: direcciones que permiten a un dispositivo enviar paquetes a sí mismo para pruebas y diagnóstico.

#### Link-Local: direcciones válidas solo dentro de un enlace o segmento de red. 
- En IPv4, estas direcciones están en `169.254.0.0/16`. Pero en IPv6, estas direcciones están en `FE80::/10`. Se utilizan para la comunicación entre dispositivos en la misma red local y no se enrutan a través de Internet. (Utilizado para Network discovery en reemplazo de ARP para IPv6).
- Se pueden crear de forma automática con el protocolo 

Todo sobre ICMPv6
|                         |-> SLAAC
|                         |
|-> Dentro de ND -> RA / RS (DCHP)
              |-> NS / NA (ARP)

- **ND**: Neighbor Discovery, es un protocolo que reemplaza a ARP en IPv6 y se utiliza para descubrir otros dispositivos en la misma red local, resolver direcciones IP a direcciones MAC y mantener información sobre los vecinos de la red.

- **RA**: Router Advertisement, es un mensaje enviado por los routers para anunciar su presencia y proporcionar información de configuración a los dispositivos en la red local.

- **RS**: Router Solicitation, es un mensaje enviado por los dispositivos para solicitar información de configuración a los routers en la red local.

- **NS**: Neighbor Solicitation, es un mensaje enviado por los dispositivos para solicitar la dirección MAC de un vecino en la red local.

- **NA**: Neighbor Advertisement, es un mensaje enviado por los dispositivos para responder a una solicitud de dirección MAC de un vecino en la red local.

- **SLAAC**: Stateless Address Autoconfiguration, es un mecanismo que permite a los dispositivos configurar automáticamente sus direcciones IPv6 sin necesidad de un servidor DHCP. Los dispositivos pueden generar su propia dirección IPv6 utilizando la información proporcionada por los routers a través de los mensajes RA.