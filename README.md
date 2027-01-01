<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">FortiGate corporate policies and application control</h1>

[Video](https://youtu.be/0reqS0mu2Xg) · [Technical report (PDF)](docs/technical-report.en.pdf)

> The screenshots come from the original lab. Identifying details have been masked in this edition.

FortiGate separates users, servers and the WAN. The configuration below combines DHCP, inter-zone access rules, DNS filtering, application control and a web application firewall. The traffic logs show which policy handled each request.

## Contents

1. [Objective](#objective)
2. [Topology and scope](#topology-and-scope)
3. [Repository structure](#repository-structure)
4. [Addressing, routes, and interfaces](#addressing-routes-and-interfaces)
5. [DHCP and DNS resolution](#dhcp-and-dns-resolution)
6. [Firewall policies and segmentation](#firewall-policies-and-segmentation)
7. [Web blocking, DNS and applications](#web-blocking-dns-and-applications)
8. [Detection and blocking of scanners](#detection-and-blocking-of-scanners)
9. [Validation of allowed web access](#validation-of-allowed-web-access)
10. [Web Application Firewall](#web-application-firewall)
11. [Validation summary](#validation-summary)
12. [Result](#result)

## Objective

Configure FortiGate to control traffic between users, servers and the Internet. Clients obtain their settings through DHCP, and two websites must remain available to authorized users.

1. Identify the interface and route for each zone.
2. Check the DHCP lease and name resolution from the user LAN.
3. Allow the intended web access and check that other services to the servers are denied.
4. Review the decisions made by DNS filtering, application control and the web application firewall (WAF).
5. Match each test to its traffic or anomaly log.

## Topology and scope

### Network diagram

![Network diagram](images/01_topologia_laboratorio.png)

The FortiGate connects the internet, the user LAN and the server LAN. On the left, the Secretaria workstation connects to the user switch. On the right, the web server connects to the server switch. The lab covers DHCP, DNS, application control and web protection.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`images/`](images/) | Topology and lab evidence. The guide includes 34 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

## Addressing, routes, and interfaces

### Default static route

![Default static route](images/02_ruta_estatica_default.png)

The default route 0.0.0.0/0 points to the gateway 192.168.42.1 through the interface WAN_INTERNET port1. This route allows the FortiGate to send all traffic towards Internet whose destination does not belong to a known local network.

### Summary of FortiGate interfaces

![Summary of FortiGate interfaces](images/03_interfaces_fortigate.png)

The interfaces panel shows the three zones of the lab: WAN_INTERNET on port1 with IP 192.168.42.103/24, LAN_USUARIOS on port2 with IP 10.8.45.1/25, and LAN_SERVIDORES on port3 with IP 10.8.45.129/28. It also shows the DHCP range for users from 10.8.45.20 to 10.8.45.120.

### Configuration of port2 as the user LAN

![Configuration of port2 as the user LAN](images/04_interfaz_port2_lan_usuarios.png)

The LAN_USUARIOS port2 interface is manually configured with 10.8.45.1/25. This address functions as the gateway for the user network 10.8.45.0/25. The checked boxes under `Administrative Access` are HTTPS, HTTP, SSH and PING. The side panel shows one active HTTP session during the test.

## DHCP and DNS resolution

### DHCP on the user LAN

![DHCP on the user LAN](images/05_dhcp_port2_lan_usuarios.png)

The DHCP server on port2 is enabled with range 10.8.45.20-10.8.45.120, mask 255.255.255.128, gateway equal to the interface IP and DNS 10.8.45.1. This allows user LAN devices to receive network parameters directly from the FortiGate.

## Firewall policies and segmentation

### Firewall policy summary

![Firewall policy summary](images/06_resumen_politicas_firewall.png)

The policy overview groups the main flows: servers to Internet, users to servers and users to Internet. The outgoing rules, the rule allowing web traffic to the server and the rule denying the rest of the traffic from users to the server network are observed.

### Policy for servers to Internet

![Policy for servers to Internet](images/07_politica_servers_to_internet.png)

The SERVERS_TO_INTERNET policy allows LAN_SERVIDORES_NET to go to WAN_INTERNET. It uses destination all, service ALL and action ACCEPT. NAT is also enabled, using the outgoing interface address.

### Security options on server outgoing

![Security options on server outgoing](images/08_politica_servers_to_internet_perfiles.png)

The second part of SERVERS_TO_INTERNET shows the flow-based mode, active NAT and disabled security profiles. This rule is used only for basic server network outgoing, separate from controls applied to users.

### Policy allowing web access to the server

![Policy allowing web access to the server](images/09_politica_allow_users_http_to_web-server.png)

The ALLOW_USERS_HTTP_TO_WEB policy allows traffic from LAN_USUARIOS_NET to the WEB_SERVER object via port3. The screenshot shows HTTP services, action ACCEPT, NAT disabled and proxy-based mode. The rule limits the destination to the web server and applies the WAF_WEB_SERVER_PROTECTION profile.

### Denial of remaining traffic to servers

![Denial of remaining traffic to servers](images/10_politica_deny_users_to_servers.png)

The DENY_USERS_TO_SERVERS policy blocks all traffic from LAN_USUARIOS_NET to LAN_SERVIDORES_NET that is not allowed by a higher rule. The action is DENY, the service is ALL and traffic violation logging is enabled.

### Policy for users to Internet

![Policy for users to Internet](images/11_politica_users_to_internet.png)

The USERS_TO_INTERNET policy allows LAN_USUARIOS_NET to go to WAN_INTERNET with service ALL and NAT enabled. This rule is the basis for user Internet access and is where Web Filter and Application Control profiles are applied.

## Web blocking, DNS and applications

### Web Filter profile for social networks

![Web Filter profile for social networks](images/12_web_filter_block_social_networks_general.png)

The BLOCK_SOCIAL_NETWORKS profile appears within Security Profiles > Web Filter. The screen shows the FortiGuard license warning, so in addition to category filtering, it supports blocking with static URLs and local DNS.

### Social Networking category blocked

![Social Networking category blocked](images/13_web_filter_categoria_social_networking.png)

Within the Web Filter profile, the Social Networking category has the action Block. This configuration represents category-based control to prevent the use of social networks from the user LAN.

### Static URL filter for social networks

![Static URL filter for social networks](images/14_web_filter_static_url_social.png)

The Static URL Filter is enabled and contains domains such as facebook.com, *.facebook.com, fb.com, *.fb.com, fbcdn.net, *.fbcdn.net, fbsbx.com and messenger.com. The entries are shown as wildcard, with action Block and status Enable.

### Application Control profile for WhatsApp

![Application Control profile for WhatsApp](images/15_application_control_perfil_whatsapp.png)

The Application Control list shows the profile BLOCK_WHATSAPP_CALLS with active reference. This profile centralizes application control related to WhatsApp, mainly to block VoIP calls.

### Blocked WhatsApp VoIP signature

![Blocked WhatsApp VoIP signature](images/16_application_control_whatsapp_voip_block.png)

Within the sensor BLOCK_WHATSAPP_CALLS, a rule with the signature WhatsApp_VoIP.Call, type Application and action Block is observed. QUIC is also shown in Block, which helps prevent certain applications from using QUIC to evade traditional controls.

### DNS Filter for itla.edu.do and subdomains

![DNS Filter for itla.edu.do and subdomains](images/17_dns_filter_block_itla.png)

The profile BLOCK_ITLA_DNS contains a Static Domain Filter with itla.edu.do as simple type and *.itla.edu.do as wildcard type. Both entries are configured as Redirect to Block Portal and are enabled.

### Block portal when accessing itla.edu.do

![Block portal when accessing itla.edu.do](images/18_portal_bloqueo_itla.png)

Navigation towards itla.edu.do shows the internal portal with the message Access blocked. The page indicates that the domain or address requested violates company policies, validating the redirection of the blocked domain.

## Detection and blocking of scanners

### Summary of IPv4 DoS policies

![Summary of IPv4 DoS policies](images/19_ipv4_dos_policies_resumen.png)

The IPv4 DoS Policy section shows three policies: DOS_BLOCK_SCANNERS_FROM_USERS on port2, DOS_BLOCK_SCANNERS_FROM_SERVERS on port3 and DOS_BLOCK_SCANNERS_FROM_WAN on port1. This demonstrates protection for users, servers and WAN zone.

### DoS Policy for users - start of anomalies

![DoS Policy for users - start of anomalies](images/20_dos_users_l3_l4_inicio.png)

The policy DOS_BLOCK_SCANNERS_FROM_USERS applies on LAN_USUARIOS port2, with origin all, destination all and service ALL. At L3, ip_src_session and ip_dst_session are monitored with threshold 200. At L4, tcp_syn_flood and tcp_port_scan are observed in Block.

### DoS Policy for users - TCP, UDP and ICMP anomalies

![DoS Policy for users - TCP, UDP and ICMP anomalies](images/21_dos_users_l4_anomalias_tcp_udp_icmp.png)

The second view shows tcp_syn_flood, tcp_port_scan, udp_flood, udp_scan, icmp_flood and icmp_sweep with action Block and defined thresholds. Origin and destination sessions remain in Monitor to observe abnormal volume without blocking all legitimate traffic.

### DoS Policy for users - SCTP and sessions

![DoS Policy for users - SCTP and sessions](images/22_dos_users_l4_sctp_y_sesiones.png)

The third view completes the policy with additional anomalies such as sctp_flood and sctp_scan in Block. TCP, UDP, ICMP and SCTP session controls are also observed in Monitor mode with threshold 200.

### DoS Policy applied on the WAN

![DoS Policy applied on the WAN](images/23_dos_wan_policy.png)

The policy DOS_BLOCK_SCANNERS_FROM_WAN applies on WAN_INTERNET port1 with source all, destination all and service ALL. The output shows that anomaly control also includes the external zone.

### Web server access

![Web server access](images/web-service-check.png)

Web server verification allows comparing the availability of its services with the events that the firewall recorded.

### Forward Traffic logs with policy denial

![Forward Traffic logs with policy denial](images/25_forward_traffic_deny_policy_violation.png)

In Log & Report > Forward Traffic, multiple events from 10.8.45.10 to 10.8.45.130 with result Deny: policy violation are observed. The Policy ID column shows DENY_USERS_TO_SERVERS (11), confirming that unauthorized traffic towards servers was blocked.

### Gateway activity

![Gateway activity](images/gateway-check.png)

The second verification is directed to the gateway. The anomaly log identifies the destination and the applied policy.

### Anomaly logs by scan

![Anomaly logs by scan](images/27_anomaly_logs_scanners.png)

In Log & Report > Anomaly, events with high severity, action clear_session and attack names such as tcp_port_scan, tcp_syn_flood, udp_scan and udp_flood are observed. This confirms that FortiGate detected scan patterns and closed abnormal sessions.

## Validation of allowed web access

### Allowed employee portal

![Allowed employee portal](images/28_portal_empleados_permitido.png)

The employees.rondontech.test page loads correctly from the user station. An internal employee portal of Rondón Technology is observed, used as evidence that allowed web access towards the server functions.

### Allowed public website

![Allowed public website](images/29_sitio_web_publico_rondon_permitido.png)

The www.rondontech.test page shows the main site of Rondón Technology. This test confirms that users can access the authorized web service on the server 10.8.45.130.

## Web Application Firewall

### WAF profile with main signatures

![WAF profile with main signatures](images/30_waf_perfil_firmas_principales.png)

The WAF_WEB_SERVER_PROTECTION profile contains enabled signatures for Cross Site Scripting, SQL Injection, Generic Attacks, Trojans and Known Exploits with action Block. Information Disclosure also appears in Allow.

### WAF - signatures and first constraints

![WAF - signatures and first constraints](images/31_waf_firmas_y_constraints_inicio.png)

The second view of WAF shows the end of the signature list, including Bad Robot in Monitor, and the start of the constraints. Controls such as Illegal HTTP Version and Illegal HTTP Request Method appear in Block.

### WAF - advanced constraints

![WAF - advanced constraints](images/32_waf_constraints_avanzados.png)

The advanced constraints section blocks conditions such as Header Length, Header Line Length, Number of Header Lines in Request, Total URL and Body Parameters Length, Number of URL Parameters, Number of Cookies in Request, Number of Ranges in Range Header and Malformed Request.

### Normal web test with HTTP 200

![Normal web test with HTTP 200](images/33_prueba_web_normal_http_200.png)

The terminal shows a normal test towards `http://www.rondontech.test/` with result Normal Page: 200. This confirms that the WAF does not block a legitimate request towards the website.

### WAF blocking XSS attack in browser

![WAF blocking XSS attack in browser](images/waf-rejection.png)

The browser shows the request blocked by the WAF profile. This result confirms the policy applied to the published web server.

## Validation summary

| Control | Lab evidence | Interpretation |
| --- | --- | --- |
| DHCP | DHCP server on `port2` | The settings show the range `10.8.45.20` to `10.8.45.120`, gateway and DNS. |
| Internet access | Default route and WAN rules | Routing selects the exit. The policy defines access and address translation. |
| Segmentation | Access to both sites and a deny log entry | Web traffic is allowed and traffic matching the deny rule is logged. |
| DNS filtering | Block portal | Redirection occurs when the client resolves the restricted domain. |
| Anomalies | Event log | The entry identifies the policy that detected the traffic. |
| WAF | HTTP `200 OK` and a rejected request | The two tests distinguish permitted and blocked requests. |

## Result

Both authorized sites loaded. The DNS filter redirected the restricted domain to the block page. FortiGate logged denied traffic and the WAF rejected the flagged request while ordinary HTTP traffic returned `200 OK`.

### Identify which control made the decision

Record the time, source and destination of each test. If the name directs the client to a block page, check the DNS log. If the name resolves to the server but the connection fails, find the session in the traffic log and check the matching policy. For the WAF, compare the normal HTTP request that returned `200` with the blocked request to the same server.

---

iClexi · [MIT License](LICENSE)
