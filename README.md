# Diseño de Red con VLSM y Enrutamiento Estático en Cisco Packet Tracer

Práctica de diseño de redes implementada en **Cisco Packet Tracer**. El proyecto aplica **VLSM (Variable Length Subnet Masking)** sobre la red base `192.168.5.0/24` para optimizar el direccionamiento IPv4 de 4 subredes LAN y 1 enlace WAN, junto con **enrutamiento estático** para garantizar conectividad total entre todos los equipos.

<img width="1911" height="948" alt="image" src="https://github.com/user-attachments/assets/baacfbb7-4e0e-4487-8600-dd183c93a3dd" />


## 1. Tabla de Direccionamiento VLSM

| Red / Enlace | Hosts Req. | Dirección de Red | Prefijo | Máscara de Subred | Primer Host (PC) | Último Host (Gateway) |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **LAN 2** | 64 | `192.168.5.0` | `/25` | `255.255.255.128` | `192.168.5.1` (PC2) | `192.168.5.126` (R1 G0/1) |
| **LAN 1** | 45 | `192.168.5.128` | `/26` | `255.255.255.192` | `192.168.5.129` (PC1) | `192.168.5.190` (R1 G0/0) |
| **LAN 3** | 14 | `192.168.5.192` | `/28` | `255.255.255.240` | `192.168.5.193` (PC3) | `192.168.5.206` (R2 G0/0) |
| **LAN 4** | 9 | `192.168.5.208` | `/28` | `255.255.255.240` | `192.168.5.209` (PC4) | `192.168.5.222` (R2 G0/1) |
| **Enlace WAN** | 2 | `192.168.5.224` | `/30` | `255.255.255.252` | `192.168.5.225` (R1 G0/0/0) | `192.168.5.226` (R2 G0/0/0) |

## 2. Explicación del Enrutamiento (Routing)

Para lograr comunicación completa (`ping` exitoso) desde el **PC1** hacia el **PC2, PC3 y PC4**, se aplican dos mecanismos de enrutamiento:

1. **Enrutamiento entre redes directamente conectadas (PC1 ↔ PC2):**
   * Tanto la **LAN 1** como la **LAN 2** están conectadas directamente al router **R1**.
   * Al configurar y encender sus interfaces (`G0/0` y `G0/1`), R1 añade ambas subredes a su tabla de enrutamiento automáticamente, permitiendo el tráfico directo entre PC1 y PC2 sin rutas adicionales.

2. **Enrutamiento Estático entre routers (PC1 ↔ PC3 y PC4):**
   * R1 no conoce de forma nativa las redes conectadas a R2 (LAN 3 y LAN 4), y R2 tampoco conoce las redes de R1 (LAN 1 y LAN 2).
   * Se configuraron **rutas estáticas** en ambos routers apuntando a la IP del siguiente salto (*next-hop*) del enlace WAN (`/30`) para habilitar tanto el envío de paquetes como la respuesta del `ping`:
     * **En R1:** Rutas hacia `192.168.5.192/28` (LAN 3) y `192.168.5.208/28` (LAN 4) a través de `192.168.5.226` (interfaz WAN de R2).
     * **En R2:** Rutas hacia `192.168.5.0/25` (LAN 2) y `192.168.5.128/26` (LAN 1) a través de `192.168.5.225` (interfaz WAN de R1).

### Comandos de Enrutamiento Aplicados

**Router 1 (R1):**
```ios
ip route 192.168.5.192 255.255.255.240 192.168.5.226
ip route 192.168.5.208 255.255.255.240 192.168.5.226
```

**Router 2 (R2):**
```ios
ip route 192.168.5.0 255.255.255.128 192.168.5.225
ip route 192.168.5.128 255.255.255.192 192.168.5.225
```

## 3. Verificación de Conectividad
* `ping 192.168.5.1` (PC1 → PC2): **Exitoso** (enrutamiento local en R1).
* `ping 192.168.5.193` (PC1 → PC3): **Exitoso** (a través de ruta estática R1 ↔ R2).
* `ping 192.168.5.209` (PC1 → PC4): **Exitoso** (a través de ruta estática R1 ↔ R2).


## HAMZA ##
