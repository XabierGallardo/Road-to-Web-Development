# Entendiendo DNS (Domanin Name Service)
El DNS (Domain Name System) es el sistema que traduce los nombres de dominio de Internet a direcciones IP.

Puedes imaginarlo como la agenda de contactos de Internet: en lugar de memorizar números, utilizas nombres fáciles de recordar.

Por ejemplo:

- Nombre de dominio: google.com
- Dirección IP: 142.250.184.14 (ejemplo de una dirección posible).

Los ordenadores necesitan direcciones IP para comunicarse entre sí, pero las personas preferimos utilizar nombres de dominio.

1. ¿Cómo funciona el DNS?

Imagina que escribes www.google.com en tu navegador.

El proceso simplificado es el siguiente:

1. Tu navegador

Escribes www.google.com

Pregunta qué IP corresponde al dominio

2. Servidor DNS

Busca la dirección IP correspondiente

Devuelve la dirección IP

3. Servidor web

Tu navegador se conecta a la dirección IP

Página web cargada

En realidad, hay más pasos internos: caché del navegador y del sistema, resolutores DNS recursivos y servidores DNS autoritativos.

2. ¿Qué ocurre técnicamente?

Cuando escribes un dominio, se realiza una consulta DNS.

Por ejemplo:

bash

nslookup google.com

El resultado será parecido a:

text

Server:         1.1.1.1
Address:        1.1.1.1#53

Name:           google.com
Address:        142.250.184.14

Esto significa:

- Server: servidor DNS que ha respondido.
- Name: dominio consultado.
- Address: dirección IP devuelta.
- 53: puerto habitual del protocolo DNS.

El puerto 53 puede utilizar UDP o TCP.

3. Tipos de registros DNS

Aquí empieza la parte especialmente interesante para desarrollo web.

El DNS no solamente traduce dominios a direcciones IP. También almacena diferentes tipos de registros.

Registro | Función | Ejemplo
A | Relaciona dominio con IPv4 | 192.168.1.10
AAAA | Relaciona dominio con IPv6 | 2001:db8::1
CNAME | Alias de otro dominio | www → ejemplo.com
MX | Servidores de correo | mail.ejemplo.com
TXT | Información de texto | Verificación de dominios
NS | Servidores DNS autoritativos | ns1.ejemplo.com
SOA | Información de autoridad de zona | Datos administrativos

Ejemplo práctico

Imagina que tienes una página web:

www.midominio.com

Tu proveedor de hosting podría configurar estos registros:

text

midominio.com       A       203.0.113.10
www.midominio.com   CNAME   midominio.com
midominio.com       MX      mail.midominio.com

Así puedes tener tu web y tu correo asociados al mismo dominio, utilizando diferentes servicios.

4. ¿Qué tipos de servidores DNS existen?

Hay cuatro conceptos importantes:

What is Domain Name System and what is the purpose of the DNS?

1. DNS recursivo

Es el servidor al que normalmente pregunta tu ordenador. Por ejemplo, Cloudflare 1.1.1.1 o Google 8.8.8.8.

Virtual Labs

2. Servidores raíz (Root DNS)

Indican dónde encontrar información sobre los dominios de nivel superior.

A Beginners Guide to DNS Resolution

3. Servidores TLD

Gestionan información de extensiones como .com, .org, .es o .net.

Home

4. Servidores autoritativos

Contienen los registros DNS oficiales de un dominio concreto.

5. ¿Qué relación tiene el DNS con el desarrollo web?

Es fundamental. Cuando desarrolles aplicaciones web, te encontrarás con DNS constantemente.

Algunos ejemplos:

- Desplegar una web: tienes que configurar los registros DNS para apuntar tu dominio a tu hosting.
- Configurar subdominios: puedes tener blog.midominio.com, api.midominio.com o admin.midominio.com.
- Configurar correo electrónico: necesitas registros MX, SPF, DKIM y DMARC.
- Configurar una API: puedes utilizar api.midominio.com para acceder a tu backend.
- Utilizar CDN: servicios como Cloudflare pueden intervenir en la resolución DNS y distribuir contenido.


*Mi recomendación como ruta de aprendizaje: después de entender DNS, estudia cómo funcionan HTTP y HTTPS, qué es un servidor web, cómo funciona un dominio y cómo desplegar una aplicación con un dominio propio. Son conceptos que se conectan directamente y constituyen una buena base para desarrollo web.*

---

# Por qué cambiar el dns a 1.1.1.1 o 1.0.0.1 me permite acceder a sitios restringidos como 1337.to?

Porque probablemente tu proveedor de Internet está aplicando un bloqueo mediante DNS a determinadas páginas, y al cambiar a Cloudflare estás utilizando un servidor DNS diferente que no aplica ese mismo bloqueo.

Te explico qué sucede.

1. Qué hace tu proveedor de Internet

Cuando intentas entrar en 1337.to, ocurre lo siguiente:

1. Tu ordenador pregunta al DNS: «¿Qué dirección IP corresponde a 1337.to?».
2. Tu router envía esa consulta al DNS de tu operador, en tu caso 192.168.1.1.
3. El DNS del operador puede tener instrucciones para bloquear determinados dominios.
4. En lugar de devolver la dirección IP correcta, puede responder con un error o una dirección incorrecta.

Esto se conoce como bloqueo DNS.

Internet Society

+1

2. Qué cambia cuando utilizas Cloudflare

Con el DNS de tu operador

Tu ordenador

DNS del operador (192.168.1.1)

Dominio bloqueado

Con Cloudflare

Tu ordenador

Cloudflare (1.1.1.1)

Resolución DNS correctaServidor de la página web

Cloudflare devuelve la dirección IP real del dominio porque su DNS público estándar no aplica esos bloqueos de contenido.

Cloudflare 1.1.1.1 docs

+1

3. ¿Significa que has cambiado tu IP?

No. Esto es importante:

- Tu IP pública sigue siendo la misma.
- Tu proveedor de Internet sigue siendo el mismo.
- Tu conexión sigue pasando por la misma red.
- Lo único que has cambiado es quién resuelve los nombres de dominio.

Por eso, cambiar el DNS no es lo mismo que utilizar una VPN.

4. ¿Puede seguir habiendo bloqueos?

Sí. Hay diferentes formas de bloquear páginas:

- Bloqueo DNS: afecta a la resolución del dominio.
- Bloqueo por dirección IP: impide conectar con determinados servidores.
- Bloqueo mediante inspección del tráfico: puede restringir conexiones aunque el DNS funcione.

Cambiar el DNS solo evita los bloqueos que dependen del servidor DNS utilizado.

5. Una comprobación interesante

Puedes comprobar qué DNS estás utilizando desde Linux Mint:

bash

nslookup 1337.to 1.1.1.1

Y compararlo con:

bash

nslookup 1337.to 192.168.1.1

Si el primero devuelve una dirección IP válida y el segundo devuelve un error o una respuesta diferente, tendrás una buena evidencia de que el bloqueo está en el DNS de tu operador.

En resumen: Cloudflare no está desbloqueando la página propiamente dicha; está resolviendo el nombre de dominio sin aplicar el filtro DNS de tu proveedor.
