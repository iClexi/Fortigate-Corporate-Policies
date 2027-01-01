<p align="right"><a href="README.md">English</a></p>

<h1 align="center">Políticas corporativas y control de aplicaciones en FortiGate</h1>

[Video](https://youtu.be/0reqS0mu2Xg) · [Informe técnico (PDF)](docs/Documentaci%C3%B3n%20T%C3%A9cnica%20Profesional.pdf)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación.

FortiGate separa a los usuarios, los servidores y la WAN. La configuración combina DHCP, reglas de acceso entre zonas, filtrado DNS, control de aplicaciones y protección web. Los registros muestran qué política atendió cada solicitud.

## Índice

1. [Objetivo](#objetivo)
2. [Topología y alcance](#topología-y-alcance)
3. [Estructura del repositorio](#estructura-del-repositorio)
4. [Direccionamiento, rutas e interfaces](#direccionamiento-rutas-e-interfaces)
5. [DHCP y resolución DNS](#dhcp-y-resolución-dns)
6. [Políticas de firewall y segmentación](#políticas-de-firewall-y-segmentación)
7. [Bloqueo web, DNS y aplicaciones](#bloqueo-web-dns-y-aplicaciones)
8. [Detección y bloqueo de escáneres](#detección-y-bloqueo-de-escáneres)
9. [Validación de acceso web permitido](#validación-de-acceso-web-permitido)
10. [Web Application Firewall](#web-application-firewall)
11. [Resumen de validación](#resumen-de-validación)
12. [Resultado](#resultado)

## Objetivo

Configurar FortiGate como punto de control entre la red de usuarios, los servidores y la salida a Internet. La práctica utiliza clientes que reciben su configuración por DHCP y dos sitios web que deben seguir disponibles para los usuarios autorizados.

1. Identificar la interfaz y la ruta de cada zona.
2. Comprobar la concesión de DHCP y la resolución de nombres desde la LAN de usuarios.
3. Permitir el acceso web previsto y comprobar la denegación de otros servicios hacia los servidores.
4. Revisar las decisiones del filtro DNS, el control de aplicaciones y el firewall de aplicaciones web (WAF).
5. Relacionar cada prueba con el registro de tráfico o de anomalías correspondiente.

## Topología y alcance

### Topología del laboratorio

![Topología del laboratorio](images/01_topologia_laboratorio.png)

El FortiGate conecta Internet, la LAN de usuarios y la LAN de servidores. A la izquierda, la estación Secretaria se conecta al switch de usuarios. A la derecha, el servidor web se conecta al switch de servidores. El laboratorio cubre DHCP, DNS, control de aplicaciones y protección web.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`images/`](images/) | Topología y evidencias de la práctica. La guía enlaza 34 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

## Direccionamiento, rutas e interfaces

### Ruta estática por defecto

![Ruta estática por defecto](images/02_ruta_estatica_default.png)

La ruta por defecto 0.0.0.0/0 apunta al gateway 192.168.42.1 mediante la interfaz WAN_INTERNET port1. Esta ruta permite que el FortiGate envíe hacia Internet todo tráfico cuyo destino no pertenezca a una red local conocida.

### Resumen de interfaces del FortiGate

![Resumen de interfaces del FortiGate](images/03_interfaces_fortigate.png)

El panel de interfaces muestra las tres zonas del laboratorio: WAN_INTERNET en port1 con IP 192.168.42.103/24, LAN_USUARIOS en port2 con IP 10.8.45.1/25 y LAN_SERVIDORES en port3 con IP 10.8.45.129/28. También se observa el rango DHCP para usuarios de 10.8.45.20 a 10.8.45.120.

### Configuración de port2 como LAN de usuarios

![Configuración de port2 como LAN de usuarios](images/04_interfaz_port2_lan_usuarios.png)

La interfaz LAN_USUARIOS port2 está configurada manualmente con 10.8.45.1/25. Esta dirección funciona como puerta de enlace de la red de usuarios 10.8.45.0/25. En `Administrative Access` están marcados HTTPS, HTTP, SSH y PING. El panel lateral muestra una sesión HTTP activa durante la prueba.

## DHCP y resolución DNS

### DHCP en la LAN de usuarios

![DHCP en la LAN de usuarios](images/05_dhcp_port2_lan_usuarios.png)

El servidor DHCP de port2 está habilitado con rango 10.8.45.20-10.8.45.120, máscara 255.255.255.128, puerta de enlace igual a la IP de la interfaz y DNS 10.8.45.1. Esto hace que los equipos de la LAN de usuarios reciban parámetros de red directamente desde el FortiGate.

## Políticas de firewall y segmentación

### Resumen de políticas de firewall

![Resumen de políticas de firewall](images/06_resumen_politicas_firewall.png)

La vista general de políticas agrupa los flujos principales: servidores hacia Internet, usuarios hacia servidores y usuarios hacia Internet. Se observan las reglas de salida, la regla que permite tráfico web hacia el servidor y la regla que deniega el resto del tráfico desde usuarios hacia la red de servidores.

### Política de servidores hacia Internet

![Política de servidores hacia Internet](images/07_politica_servers_to_internet.png)

La política SERVERS_TO_INTERNET permite que LAN_SERVIDORES_NET salga hacia WAN_INTERNET. Usa destino all, servicio ALL y acción ACCEPT. También se observa NAT habilitado, usando la dirección de salida de la interfaz.

### Opciones de seguridad en la salida de servidores

![Opciones de seguridad en la salida de servidores](images/08_politica_servers_to_internet_perfiles.png)

La segunda parte de SERVERS_TO_INTERNET muestra el modo flow-based, NAT activo y los perfiles de seguridad apagados. Esta regla se usa solo para salida básica de la red de servidores, separada de los controles aplicados a usuarios.

### Política que permite acceso web al servidor

![Política que permite acceso web al servidor](images/09_politica_allow_users_http_to_web-server.png)

La política ALLOW_USERS_HTTP_TO_WEB permite tráfico desde LAN_USUARIOS_NET hacia el objeto WEB_SERVER por port3. En la captura se ven los servicios HTTP, acción ACCEPT, NAT deshabilitado y modo proxy-based. La regla limita el destino al servidor web y tiene aplicado el perfil WAF_WEB_SERVER_PROTECTION.

### Denegación del resto del tráfico hacia servidores

![Denegación del resto del tráfico hacia servidores](images/10_politica_deny_users_to_servers.png)

La política DENY_USERS_TO_SERVERS bloquea todo tráfico de LAN_USUARIOS_NET hacia LAN_SERVIDORES_NET que no sea permitido por una regla superior. La acción es DENY, el servicio es ALL y está habilitado el registro de tráfico de violación.

### Política de usuarios hacia Internet

![Política de usuarios hacia Internet](images/11_politica_users_to_internet.png)

La política USERS_TO_INTERNET permite que LAN_USUARIOS_NET salga hacia WAN_INTERNET con servicio ALL y NAT habilitado. Esta regla es la base del acceso a Internet de usuarios y es donde se aplican los perfiles de Web Filter y Application Control.

## Bloqueo web, DNS y aplicaciones

### Perfil Web Filter para redes sociales

![Perfil Web Filter para redes sociales](images/12_web_filter_block_social_networks_general.png)

El perfil BLOCK_SOCIAL_NETWORKS aparece dentro de Security Profiles > Web Filter. La pantalla muestra la advertencia de licencia de FortiGuard, por lo que además del filtro por categoría se apoya el bloqueo con URL estáticas y DNS local.

### Categoría Social Networking bloqueada

![Categoría Social Networking bloqueada](images/13_web_filter_categoria_social_networking.png)

Dentro del perfil Web Filter se observa la categoría Social Networking con acción Block. Esta configuración representa el control por categoría para impedir el uso de redes sociales desde la LAN de usuarios.

### Filtro estático de URL para redes sociales

![Filtro estático de URL para redes sociales](images/14_web_filter_static_url_social.png)

El Static URL Filter está habilitado y contiene dominios como facebook.com, *.facebook.com, fb.com, *.fb.com, fbcdn.net, *.fbcdn.net, fbsbx.com y messenger.com. Las entradas se muestran como wildcard, con acción Block y estado Enable.

### Perfil de Application Control para WhatsApp

![Perfil de Application Control para WhatsApp](images/15_application_control_perfil_whatsapp.png)

La lista de Application Control muestra el perfil BLOCK_WHATSAPP_CALLS con referencia activa. Este perfil centraliza el control de aplicaciones relacionado con WhatsApp, principalmente para bloquear llamadas VoIP.

### Firma WhatsApp VoIP bloqueada

![Firma WhatsApp VoIP bloqueada](images/16_application_control_whatsapp_voip_block.png)

Dentro del sensor BLOCK_WHATSAPP_CALLS se observa una regla con la firma WhatsApp_VoIP.Call, tipo Application y acción Block. También se ve QUIC en Block, lo que ayuda a evitar que ciertas aplicaciones usen QUIC para evadir controles tradicionales.

### DNS Filter para itla.edu.do y subdominios

![DNS Filter para itla.edu.do y subdominios](images/17_dns_filter_block_itla.png)

El perfil BLOCK_ITLA_DNS contiene un Static Domain Filter con itla.edu.do tipo simple y *.itla.edu.do tipo wildcard. Ambas entradas están configuradas como Redirect to Block Portal y están habilitadas.

### Portal de bloqueo al acceder a itla.edu.do

![Portal de bloqueo al acceder a itla.edu.do](images/18_portal_bloqueo_itla.png)

La navegación hacia itla.edu.do muestra el portal interno con el mensaje Acceso bloqueado. La página indica que el dominio o dirección solicitada viola las políticas de la empresa, validando la redirección del dominio bloqueado.

## Detección y bloqueo de escáneres

### Resumen de políticas IPv4 DoS

![Resumen de políticas IPv4 DoS](images/19_ipv4_dos_policies_resumen.png)

La sección IPv4 DoS Policy muestra tres políticas: DOS_BLOCK_SCANNERS_FROM_USERS en port2, DOS_BLOCK_SCANNERS_FROM_SERVERS en port3 y DOS_BLOCK_SCANNERS_FROM_WAN en port1. Esto evidencia protección para usuarios, servidores y zona WAN.

### DoS Policy para usuarios - inicio de anomalías

![DoS Policy para usuarios - inicio de anomalías](images/20_dos_users_l3_l4_inicio.png)

La política DOS_BLOCK_SCANNERS_FROM_USERS aplica sobre LAN_USUARIOS port2, con origen all, destino all y servicio ALL. En L3 se monitorean ip_src_session e ip_dst_session con umbral 200. En L4 se observan tcp_syn_flood y tcp_port_scan en Block.

### DoS Policy para usuarios - anomalías TCP, UDP e ICMP

![DoS Policy para usuarios - anomalías TCP, UDP e ICMP](images/21_dos_users_l4_anomalias_tcp_udp_icmp.png)

La segunda vista muestra tcp_syn_flood, tcp_port_scan, udp_flood, udp_scan, icmp_flood e icmp_sweep con acción Block y umbrales definidos. Las sesiones por origen y destino quedan en Monitor para observar volumen anormal sin bloquear todo el tráfico legítimo.

### DoS Policy para usuarios - SCTP y sesiones

![DoS Policy para usuarios - SCTP y sesiones](images/22_dos_users_l4_sctp_y_sesiones.png)

La tercera vista completa la política con anomalías adicionales como sctp_flood y sctp_scan en Block. También se observan controles de sesiones TCP, UDP, ICMP y SCTP en modo Monitor con umbral 200.

### DoS Policy aplicada en la WAN

![DoS Policy aplicada en la WAN](images/23_dos_wan_policy.png)

La política DOS_BLOCK_SCANNERS_FROM_WAN se aplica sobre WAN_INTERNET port1 con origen all, destino all y servicio ALL. La salida muestra que el control de anomalías también contempla la zona externa.

### Acceso al servidor web

![Acceso al servidor web](images/web-service-check.png)

La comprobación del servidor web permite contrastar la disponibilidad de sus servicios con los eventos que registró el firewall.

### Logs de Forward Traffic con denegación por política

![Logs de Forward Traffic con denegación por política](images/25_forward_traffic_deny_policy_violation.png)

En Log & Report > Forward Traffic se observan múltiples eventos desde 10.8.45.10 hacia 10.8.45.130 con resultado Deny: policy violation. La columna Policy ID muestra DENY_USERS_TO_SERVERS (11), confirmando que el tráfico no permitido hacia servidores fue bloqueado.

### Actividad en la puerta de enlace

![Actividad en la puerta de enlace](images/gateway-check.png)

La segunda comprobación se dirige a la puerta de enlace. El registro de anomalías identifica el destino y la política aplicada.

### Logs de anomalías por escaneo

![Logs de anomalías por escaneo](images/27_anomaly_logs_scanners.png)

En Log & Report > Anomaly se observan eventos con severidad alta, acción clear_session y nombres de ataque como tcp_port_scan, tcp_syn_flood, udp_scan y udp_flood. Esto confirma que FortiGate detectó patrones de escaneo y cerró sesiones anómalas.

## Validación de acceso web permitido

### Portal de empleados permitido

![Portal de empleados permitido](images/28_portal_empleados_permitido.png)

La página empleados.rondontech.test carga correctamente desde la estación de usuario. Se observa un portal interno de empleados de Rondón Technology, usado como evidencia de que el acceso web permitido hacia el servidor funciona.

### Sitio web público permitido

![Sitio web público permitido](images/29_sitio_web_publico_rondon_permitido.png)

La página www.rondontech.test muestra el sitio principal de Rondón Technology. Esta prueba confirma que los usuarios pueden acceder al servicio web autorizado en el servidor 10.8.45.130.

## Web Application Firewall

### Perfil WAF con firmas principales

![Perfil WAF con firmas principales](images/30_waf_perfil_firmas_principales.png)

El perfil WAF_WEB_SERVER_PROTECTION contiene firmas habilitadas para Cross Site Scripting, SQL Injection, Generic Attacks, Trojans y Known Exploits con acción Block. También aparece Information Disclosure en Allow.

### WAF - firmas y primeros constraints

![WAF - firmas y primeros constraints](images/31_waf_firmas_y_constraints_inicio.png)

La segunda vista del WAF muestra el final de la lista de firmas, incluyendo Bad Robot en Monitor, y el inicio de los constraints. Se observan controles como Illegal HTTP Version e Illegal HTTP Request Method en Block.

### WAF - constraints avanzados

![WAF - constraints avanzados](images/32_waf_constraints_avanzados.png)

La sección de constraints avanzados bloquea condiciones como Header Length, Header Line Length, Number of Header Lines in Request, Total URL and Body Parameters Length, Number of URL Parameters, Number of Cookies in Request, Number of Ranges in Range Header y Malformed Request.

### Prueba web normal con HTTP 200

![Prueba web normal con HTTP 200](images/33_prueba_web_normal_http_200.png)

La terminal muestra una prueba normal hacia `http://www.rondontech.test/` con resultado Página normal: 200. Esto confirma que el WAF no bloquea una solicitud legítima hacia el sitio web.

### WAF bloqueando ataque XSS en navegador

![WAF bloqueando ataque XSS en navegador](images/waf-rejection.png)

El navegador muestra el bloqueo de la solicitud por el perfil WAF. Este resultado confirma la aplicación de la política al servidor web publicado.

## Resumen de validación

| Control | Evidencia de la práctica | Cómo interpretarla |
| --- | --- | --- |
| DHCP | Servidor DHCP de `port2` | Se ve el rango `10.8.45.20` a `10.8.45.120`, la puerta de enlace y el DNS. |
| Salida a Internet | Ruta por defecto y reglas hacia la WAN | La ruta selecciona la salida y la política define el acceso y la traducción de direcciones. |
| Segmentación | Acceso a los dos sitios y registro de denegación | Se permite el servicio web y se registra el tráfico que coincide con la regla de denegación. |
| Filtrado DNS | Portal de bloqueo | La redirección se observa al resolver el dominio restringido. |
| Anomalías | Registro de eventos | El registro permite identificar la política que detectó el tráfico. |
| WAF | Respuesta HTTP `200 OK` y petición rechazada | Las dos pruebas distinguen una petición permitida del caso bloqueado. |

## Resultado

Los dos sitios autorizados abrieron. El filtro DNS redirigió el dominio restringido al portal de bloqueo. FortiGate registró el tráfico denegado y el WAF rechazó la solicitud señalada. La solicitud HTTP normal devolvió `200 OK`.

### Identificar qué control tomó la decisión

Anota la hora, el origen y el destino de cada prueba. Si el nombre dirige al portal de bloqueo, comprueba el registro DNS. Si el nombre resuelve al servidor y la conexión falla, busca la sesión en el registro de tráfico y revisa la política aplicada. Para el WAF, compara la solicitud HTTP normal que devolvió `200` con la entrada de bloqueo del mismo servidor.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
