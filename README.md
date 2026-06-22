# 08 - Zone-Based Firewall Enterprise Lab

Simulación de una arquitectura empresarial con Zone-Based Firewall (ZBF), core multilayer con segmentación departamental, DMZ aislada físicamente y zona de administración separada.
Implementada en Cisco Packet Tracer.

## Escenario

Empresa con 4 zonas de seguridad gestionadas por un firewall stateful (ZBF), y un core multilayer que segmenta tráfico interno por departamento:

- **OUTSIDE** → Internet, simulado mediante ISP y router externo
- **INSIDE** → Red interna con 3 departamentos (Sales, IT, Finance) detrás de un switch Core multilayer
- **DMZ** → Servidor público (Web/DNS), aislado físicamente del Core
- **MGMT** → Red de administración con acceso total a las demás zonas

A diferencia de labs anteriores donde la DMZ colgaba del mismo switch que la red interna, en este diseño **cada zona tiene su propia interfaz física dedicada en el Firewall**, eliminando cualquier camino físico entre DMZ e Inside que no pase por una política explícita del firewall.

## Topología

```
                    PC-INTERNET
                         |
                    R-ISP-01
                         |
                    R-OUTSIDE-01
                         |
                  [Serial OUTSIDE]
                         |
                    FW-EDGE-01 (Cisco 2911)
                   /      |       \
               Gi0/1    Gi0/0     Gi0/2
            [INSIDE]   [MGMT]     [DMZ]
                |          |         |
          SW-CORE-01   SW-MGMT-01  SW-DMZ-01
        (Multilayer)      |          |
         /    |    \   PC-ADMIN   SRV-DMZ-01
        /     |     \             (Web + DNS)
   VLAN10  VLAN20  VLAN30
   SALES    IT     FINANCE
     |       |        |
  SW-A    SW-B      SW-C
     |       |        |
   PCs     PCs      PCs
```

## Direccionamiento IP

### Enlaces WAN
| Enlace | Red | IP A | IP B |
|---|---|---|---|
| PC-Internet ↔ ISP | 8.8.8.0/30 | 8.8.8.2 (PC) | 8.8.8.1 (ISP) |
| ISP ↔ OUTSIDE | 100.64.0.0/30 | 100.64.0.1 (ISP) | 100.64.0.2 (OUTSIDE) |
| OUTSIDE ↔ Firewall | 203.0.113.0/30 | 203.0.113.1 (OUTSIDE) | 203.0.113.2 (Firewall) |

### Zonas del Firewall
| Zona | Interfaz Firewall | Red | Gateway |
|---|---|---|---|
| INSIDE | Gi0/1 | 10.10.0.0/30 | 10.10.0.1 |
| MGMT | Gi0/0 | 10.10.50.0/24 | 10.10.50.1 |
| DMZ | Gi0/2 | 10.10.40.0/24 | 10.10.40.1 |

### VLANs internas (en SW-CORE-01)
| VLAN | Departamento | Red | Gateway (SVI) |
|---|---|---|---|
| 10 | Sales | 10.10.10.0/24 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.1 |
| 30 | Finance | 10.10.30.0/24 | 10.10.30.1 |

## Tecnologías implementadas

- Zone-Based Firewall (ZBF) con inspección stateful
- Security Zones y Zone Pairs
- Class-maps y Policy-maps por tipo de tráfico
- Switch multilayer (Catalyst 3560) con routing inter-VLAN
- VLANs departamentales con trunks 802.1Q
- ACL extendidas para control de acceso entre VLANs internas
- DHCP nativo en switch Core por VLAN
- DMZ físicamente aislada del Core
- Licencia de seguridad (securityk9) habilitada

## Zonas de seguridad y políticas

| Origen | Destino | Resultado | Mecanismo |
|---|---|---|---|
| INSIDE | OUTSIDE | ✅ Permitido | Zone-pair + inspect |
| INSIDE | DMZ | ✅ Permitido | Zone-pair + inspect |
| OUTSIDE | DMZ | ✅ Permitido solo HTTP/HTTPS/DNS | Zone-pair + class-map específico |
| OUTSIDE | INSIDE | ❌ Denegado | Sin zone-pair (default deny) |
| MGMT | INSIDE / DMZ / OUTSIDE | ✅ Permitido | Zone-pair + inspect |
| Sales | IT / Finance | ❌ Denegado | ACL en SVI del Core |
| IT | Finance | ❌ Denegado | ACL en SVI del Core |

## Comandos clave

### Activación de licencia de seguridad (requerida para ZBF)
```cisco
license boot module c2900 technology-package securityk9
end
write memory
reload
```

### Creación de zonas de seguridad
```cisco
zone security Z-OUTSIDE
zone security Z-INSIDE
zone security Z-DMZ
zone security Z-MGMT
```

### Asignación de interfaces a zonas
```cisco
interface Serial0/3/0
 zone-member security Z-OUTSIDE

interface GigabitEthernet0/1
 zone-member security Z-INSIDE

interface GigabitEthernet0/2
 zone-member security Z-DMZ

interface GigabitEthernet0/0
 zone-member security Z-MGMT
```

### Política OUTSIDE → DMZ (la más restrictiva)
```cisco
class-map type inspect match-any CM-OUTSIDE-TO-DMZ
 match protocol http
 match protocol https
 match protocol dns

policy-map type inspect PM-OUTSIDE-TO-DMZ
 class type inspect CM-OUTSIDE-TO-DMZ
  inspect
 class class-default
  drop

zone-pair security ZP-OUTSIDE-TO-DMZ source Z-OUTSIDE destination Z-DMZ
 service-policy type inspect PM-OUTSIDE-TO-DMZ
```

### ACL entre VLANs internas (con protección DHCP)
```cisco
ip access-list extended ACL-SALES-RESTRICT
 permit udp any any eq 67
 permit udp any any eq 68
 deny ip 10.10.10.0 0.0.0.255 10.10.20.0 0.0.0.255
 deny ip 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
 permit ip any any

interface vlan 10
 ip access-group ACL-SALES-RESTRICT in
```

## Resultados de pruebas

| # | Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| 1 | PC-Internet → ISP → OUTSIDE → Firewall (ping) | ✅ Permitido | ✅ Correcto |
| 2 | OUTSIDE → DMZ (ping/ICMP) | ❌ Bloqueado | ✅ Correcto |
| 3 | OUTSIDE → DMZ (HTTP) | ✅ Permitido | ✅ Correcto |
| 4 | OUTSIDE → INSIDE (ping) | ❌ Bloqueado | ✅ Correcto |
| 5 | INSIDE → OUTSIDE (ping) | ✅ Permitido | ✅ Correcto |
| 6 | INSIDE → DMZ (ping) | ✅ Permitido | ✅ Correcto |
| 7 | Sales → IT (ping) | ❌ Bloqueado | ✅ Correcto |
| 8 | Sales → Finance (ping) | ❌ Bloqueado | ✅ Correcto |
| 9 | IT → Finance (ping) | ❌ Bloqueado | ✅ Correcto |
| 10 | DHCP automático en las 3 VLANs | ✅ Funcional | ✅ Correcto |

## Troubleshooting realizado

### Problema 1 — Comando `zone security` rechazado
Al intentar crear las zonas de seguridad, el IOS devolvía `Invalid input detected`.

**Causa:** La licencia `securityk9` estaba deshabilitada por defecto en el router (`security disable`), y Zone-Based Firewall pertenece a ese paquete de funciones.

**Solución:**
```cisco
license boot module c2900 technology-package securityk9
write memory
reload
```
Tras el reinicio, la licencia quedó activa en modo `Evaluation` y los comandos de ZBF funcionaron correctamente.

### Problema 2 — Encapsulación trunk rechazada en switches 2960
Al configurar `switchport mode trunk` en los switches de departamento, el IOS devolvía:
```
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

**Solución:** Especificar la encapsulación antes del modo trunk:
```cisco
switchport trunk encapsulation dot1q
switchport mode trunk
```

### Problema 3 — Riesgo de bloquear DHCP con las ACLs entre VLANs
Aprendizaje aplicado de un lab anterior (Enterprise DMZ & Firewall Lab): una ACL restrictiva mal ordenada puede bloquear tráfico esencial sin querer (en ese caso fue ICMP de administración, aquí el riesgo era el broadcast de DHCP).

**Prevención:** Se agregaron permisos explícitos para los puertos UDP 67/68 (DHCP) **antes** de las reglas de denegación entre departamentos, evitando que las PCs internas perdieran la capacidad de obtener IP automática.

## Conceptos aprendidos

- Diferencia entre ACL stateless y Zone-Based Firewall stateful
- Diseño de DMZ con aislamiento físico real, no solo lógico
- Uso de un switch multilayer para justificar segmentación departamental
- Importancia del orden de evaluación en ACLs y su efecto en servicios de infraestructura (DHCP)
- Activación de licencias de funciones de seguridad en IOS
- Diseño de políticas de firewall por tipo de protocolo, no solo por IP

## Archivo Packet Tracer
[Descargar proyecto (.pkt)](Zone-Based-Firewall-Lab.pkt)
