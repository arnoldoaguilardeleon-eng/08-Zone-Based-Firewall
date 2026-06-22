# Configuration Documentation
## 08 - Zone-Based Firewall Enterprise Lab

---

## 1. R-ISP-01

### Identidad
```cisco
enable
configure terminal
hostname ISP
no ip domain-lookup
```

### Interfaces
```cisco
interface GigabitEthernet0/0
 description LINK_TO_INTERNET_PC
 ip address 8.8.8.1 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description LINK_TO_OUTSIDE
 ip address 100.64.0.1 255.255.255.252
 no shutdown
```

### Rutas estáticas hacia la empresa
```cisco
ip route 203.0.113.0 255.255.255.252 100.64.0.2
ip route 10.10.0.0 255.255.255.252 100.64.0.2
ip route 10.10.10.0 255.255.255.0 100.64.0.2
ip route 10.10.20.0 255.255.255.0 100.64.0.2
ip route 10.10.30.0 255.255.255.0 100.64.0.2
ip route 10.10.40.0 255.255.255.0 100.64.0.2
ip route 10.10.50.0 255.255.255.0 100.64.0.2
```

---

## 2. R-OUTSIDE-01

### Identidad
```cisco
enable
configure terminal
hostname OUTSIDE
no ip domain-lookup
```

### Interfaces
```cisco
interface GigabitEthernet0/1
 description LINK_TO_ISP
 ip address 100.64.0.2 255.255.255.252
 no shutdown

interface Serial0/2/0
 description LINK_TO_FIREWALL
 ip address 203.0.113.1 255.255.255.252
 clock rate 64000
 no shutdown
```

### Ruta por defecto hacia el ISP
```cisco
ip route 0.0.0.0 0.0.0.0 100.64.0.1
```

### Rutas estáticas hacia la red interna de la empresa
```cisco
ip route 10.10.0.0 255.255.255.252 203.0.113.2
ip route 10.10.10.0 255.255.255.0 203.0.113.2
ip route 10.10.20.0 255.255.255.0 203.0.113.2
ip route 10.10.30.0 255.255.255.0 203.0.113.2
ip route 10.10.40.0 255.255.255.0 203.0.113.2
ip route 10.10.50.0 255.255.255.0 203.0.113.2
```

---

## 3. FW-EDGE-01 (Cisco 2911)

### Identidad y seguridad básica
```cisco
enable
configure terminal
hostname FW-EDGE-01
no ip domain-lookup

username admin privilege 15 secret TechNova2026
enable secret TechNovaEnable2026
service password-encryption
```

### Activación de licencia de seguridad (requerida para ZBF)
```cisco
license boot module c2900 technology-package securityk9
end
write memory
reload
```
> Tras el reload, verificar con `show version` que la línea `security` muestre `securityk9` en lugar de `disable`.

### Interfaces
```cisco
interface Serial0/3/0
 description LINK_TO_OUTSIDE
 ip address 203.0.113.2 255.255.255.252
 no shutdown

interface GigabitEthernet0/0
 description LINK_TO_MGMT
 ip address 10.10.50.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 description LINK_TO_CORE_INSIDE
 ip address 10.10.0.1 255.255.255.252
 no shutdown

interface GigabitEthernet0/2
 description LINK_TO_DMZ
 ip address 10.10.40.1 255.255.255.0
 no shutdown
```

### Rutas
```cisco
ip route 10.10.10.0 255.255.255.0 10.10.0.2
ip route 10.10.20.0 255.255.255.0 10.10.0.2
ip route 10.10.30.0 255.255.255.0 10.10.0.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### Zonas de seguridad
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

### Política INSIDE → OUTSIDE
```cisco
class-map type inspect match-any CM-INSIDE-TO-OUTSIDE
 match protocol tcp
 match protocol udp
 match protocol icmp

policy-map type inspect PM-INSIDE-TO-OUTSIDE
 class type inspect CM-INSIDE-TO-OUTSIDE
  inspect
 class class-default
  drop

zone-pair security ZP-INSIDE-TO-OUTSIDE source Z-INSIDE destination Z-OUTSIDE
 service-policy type inspect PM-INSIDE-TO-OUTSIDE
```

### Política OUTSIDE → DMZ (solo HTTP/HTTPS/DNS)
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

### Política INSIDE → DMZ
```cisco
class-map type inspect match-any CM-INSIDE-TO-DMZ
 match protocol tcp
 match protocol udp
 match protocol icmp

policy-map type inspect PM-INSIDE-TO-DMZ
 class type inspect CM-INSIDE-TO-DMZ
  inspect
 class class-default
  drop

zone-pair security ZP-INSIDE-TO-DMZ source Z-INSIDE destination Z-DMZ
 service-policy type inspect PM-INSIDE-TO-DMZ
```

### Política MGMT → todas las zonas
```cisco
class-map type inspect match-any CM-MGMT-TO-ALL
 match protocol tcp
 match protocol udp
 match protocol icmp

policy-map type inspect PM-MGMT-TO-ALL
 class type inspect CM-MGMT-TO-ALL
  inspect
 class class-default
  drop

zone-pair security ZP-MGMT-TO-INSIDE source Z-MGMT destination Z-INSIDE
 service-policy type inspect PM-MGMT-TO-ALL

zone-pair security ZP-MGMT-TO-DMZ source Z-MGMT destination Z-DMZ
 service-policy type inspect PM-MGMT-TO-ALL

zone-pair security ZP-MGMT-TO-OUTSIDE source Z-MGMT destination Z-OUTSIDE
 service-policy type inspect PM-MGMT-TO-ALL
```

> Nota: No se crea zone-pair para OUTSIDE → INSIDE ni OUTSIDE → MGMT.
> En Zone-Based Firewall, cualquier par de zonas sin política explícita queda denegado por defecto.

---

## 4. SW-CORE-01 (Cisco Catalyst 3560 - Multilayer)

### Identidad y seguridad básica
```cisco
enable
configure terminal
hostname SW-CORE-01
no ip domain-lookup

username admin privilege 15 secret TechNova2026
enable secret TechNovaEnable2026
service password-encryption

banner motd #
=================================================
 TECHNOVA CORPORATE NETWORK
 AUTHORIZED ACCESS ONLY
=================================================
#
```

### Activar routing (lo convierte en multilayer)
```cisco
ip routing
```

### VLANs
```cisco
vlan 10
 name SALES
vlan 20
 name IT
vlan 30
 name FINANCE
```

### SVIs (gateways de cada VLAN)
```cisco
interface vlan 10
 description SALES_GATEWAY
 ip address 10.10.10.1 255.255.255.0
 no shutdown

interface vlan 20
 description IT_GATEWAY
 ip address 10.10.20.1 255.255.255.0
 no shutdown

interface vlan 30
 description FINANCE_GATEWAY
 ip address 10.10.30.1 255.255.255.0
 no shutdown
```

### Enlace hacia el Firewall
```cisco
interface gigabitEthernet 0/1
 description LINK_TO_FIREWALL
 no switchport
 ip address 10.10.0.2 255.255.255.252
 no shutdown
```

### Ruta por defecto hacia el Firewall
```cisco
ip route 0.0.0.0 0.0.0.0 10.10.0.1
```

### Puertos trunk hacia switches de departamento
```cisco
interface fastEthernet 0/1
 description LINK_TO_SALES_SWITCH
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown

interface fastEthernet 0/2
 description LINK_TO_IT_SWITCH
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 20
 no shutdown

interface fastEthernet 0/3
 description LINK_TO_FINANCE_SWITCH
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 30
 no shutdown
```

### DHCP nativo por VLAN
```cisco
ip dhcp excluded-address 10.10.10.1 10.10.10.9
ip dhcp excluded-address 10.10.20.1 10.10.20.9
ip dhcp excluded-address 10.10.30.1 10.10.30.9

ip dhcp pool SALES
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 8.8.8.8

ip dhcp pool IT
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 8.8.8.8

ip dhcp pool FINANCE
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 8.8.8.8
```

### ACLs entre VLANs internas (con protección DHCP)
```cisco
ip access-list extended ACL-SALES-RESTRICT
 permit udp any any eq 67
 permit udp any any eq 68
 deny ip 10.10.10.0 0.0.0.255 10.10.20.0 0.0.0.255
 deny ip 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
 permit ip any any

ip access-list extended ACL-FINANCE-RESTRICT
 permit udp any any eq 67
 permit udp any any eq 68
 deny ip 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
 deny ip 10.10.20.0 0.0.0.255 10.10.30.0 0.0.0.255
 permit ip any any

interface vlan 10
 ip access-group ACL-SALES-RESTRICT in

interface vlan 30
 ip access-group ACL-FINANCE-RESTRICT in
```

---

## 5. Switches de departamento (SW-SALES-01 / SW-IT-01 / SW-FINANCE-01)

### Ejemplo con SW-SALES-01 (mismo patrón para IT y Finance, cambiando VLAN)
```cisco
enable
configure terminal
hostname SW-SALES-01
no ip domain-lookup

vlan 10
 name SALES

interface fastEthernet 0/1
 description LINK_TO_CORE
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown

interface range fastEthernet 0/2-3
 switchport mode access
 switchport access vlan 10
 no shutdown
```

---

## 6. Direccionamiento de dispositivos finales

| Dispositivo | IP | Máscara | Gateway | Método |
|---|---|---|---|---|
| PC-INTERNET | 8.8.8.2 | 255.255.255.252 | 8.8.8.1 | Estático |
| PC-ADMIN | 10.10.50.10 | 255.255.255.0 | 10.10.50.1 | Estático |
| SRV-DMZ-01 | 10.10.40.10 | 255.255.255.0 | 10.10.40.1 | Estático |
| PC-SALES-XX | 10.10.10.10+ | 255.255.255.0 | 10.10.10.1 | DHCP |
| PC-IT-XX | 10.10.20.10+ | 255.255.255.0 | 10.10.20.1 | DHCP |
| PC-FIN-XX | 10.10.30.10+ | 255.255.255.0 | 10.10.30.1 | DHCP |

---

## 7. Verificación

```cisco
! Firewall - Licencia
show version

! Firewall - Zonas y políticas
show zone security
show zone-pair security
show policy-map type inspect zone-pair sessions

! Core - VLANs y trunks
show vlan brief
show interfaces trunk
show ip interface brief
show ip route

! Core - DHCP
show ip dhcp binding

! Core - ACLs
show access-lists
show ip interface vlan 10
```

---

## 8. Pruebas de conectividad (orden recomendado)

```cisco
! 1. Verificar capa 3 de extremo a extremo
ping 8.8.8.1     (PC-Internet → ISP)
ping 100.64.0.2  (PC-Internet → OUTSIDE)
ping 203.0.113.2 (PC-Internet → Firewall)

! 2. Verificar política OUTSIDE → DMZ (debe fallar ICMP, funcionar HTTP)
ping 10.10.40.10           → debe fallar
http://10.10.40.10         → debe funcionar (en navegador)

! 3. Verificar bloqueo OUTSIDE → INSIDE (debe fallar completamente)
ping 10.10.10.X            → debe fallar

! 4. Verificar permisos INSIDE → OUTSIDE / DMZ (deben funcionar)
ping 8.8.8.2
ping 10.10.40.10

! 5. Verificar aislamiento entre departamentos (deben fallar)
Sales → ping 10.10.20.X    (IT)
Sales → ping 10.10.30.X    (Finance)
IT    → ping 10.10.30.X    (Finance)

! 6. Verificar DHCP no afectado por las ACLs
Cambiar cualquier PC a modo DHCP y confirmar que recibe IP
```
