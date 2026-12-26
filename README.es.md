[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">Políticas y controles de aplicaciones en FortiGate</h1>

<p align="center"><a href="https://youtu.be/0reqS0mu2Xg">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentaci%C3%B3n%20T%C3%A9cnica%20Profesional.pdf">Informe técnico</a></p>

Lee el cortafuegos desde la perspectiva del usuario. Una solicitud web puede estar permitida mientras se deniega otro acceso a los servidores. Sigue la regla, el evento y una respuesta normal de la aplicación.

![Topología original · Políticas y controles de aplicaciones en FortiGate](images/01_topologia_laboratorio.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Orden de políticas](images/06_resumen_politicas_firewall.png) | Imagen 06 |
| 2 | [Acceso web](images/09_politica_allow_users_http_to_web-server.png) | Imagen 09 |
| 3 | [Segmentación](images/10_politica_deny_users_to_servers.png) | Imagen 10 |
| 4 | [Registro de política](images/25_forward_traffic_deny_policy_violation.png) | Imagen 25 |
| 5 | [Perfil WAF](images/30_waf_perfil_firmas_principales.png) | Imagen 30 |
| 6 | [Respuesta HTTP](images/33_prueba_web_normal_http_200.png) | Imagen 33 |

Compara origen, destino, servicio y hora del evento. Una conexión denegada y un evento del filtro de aplicaciones responden a preguntas diferentes.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
