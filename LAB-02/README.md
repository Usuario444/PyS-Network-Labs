<div align="center">

# 🌐 LAB-02: STP Root Primary / Secondary, Rapid-PVST+ y PortFast

**PyS Networks — Topología Redundante Distribución / Acceso en GNS3 (CCNA 200-301)**

![GNS3](https://img.shields.io/badge/GNS3-Lab_02-2F6DB5?style=for-the-badge&logo=gns3&logoColor=white)
![Cisco IOSv](https://img.shields.io/badge/Cisco-IOSv_%2F_IOSvL2-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Rapid-PVST+](https://img.shields.io/badge/STP-Rapid--PVST%2B-163A5F?style=for-the-badge)
![LACP](https://img.shields.io/badge/EtherChannel-LACP-2878A8?style=for-the-badge)
![PortFast](https://img.shields.io/badge/Layer_2-PortFast-008B8B?style=for-the-badge)

</div>

---

## 🎯 Resumen del Laboratorio

Diseño e implementación de una red empresarial redundante de dos capas (**Distribución** y **Acceso**) más un router **Router-on-a-Stick** para segmentar tres áreas corporativas (**Ventas**, **Soporte** y **Administración**). El laboratorio controla de forma determinística la elección del **Root Bridge** por VLAN mediante **Rapid-PVST+**, agrega enlaces entre distribución con **EtherChannel LACP** y optimiza el tiempo de convergencia en puertos de usuario y enlace hacia router mediante **PortFast**.

![Diagrama de Topología LAB-02](diagrama-topologia-LAB02.jpg)

---

## 🗺️ Topología

![Topología LAB-02](topologia-GNS3-LAB02.png)

---

## 🧰 Tecnologías Implementadas

| 🔧 Tecnología | 📋 Implementación en el Laboratorio |
| :--- | :--- |
| 🌳 **Rapid-PVST+** | Habilitado en los 4 switches (`spanning-tree mode rapid-pvst`) para convergencia rápida con una instancia STP por VLAN. |
| 👑 **Root Primary / Secondary** | Balanceo de tráfico por VLAN: `SW1-DIST` como Root Primary de VLANs `10, 20` y Secondary de `30`; `SW2-DIST` como Root Primary de VLAN `30` y Secondary de `10, 20`. |
| ⚡ **PortFast** | Habilitado en puertos de acceso hacia hosts (`Gi0/2 - Gi0/3` en `SW3-ACC` y `SW4-ACC`) y en modo trunk (`spanning-tree portfast trunk`) en `SW1-DIST Gi0/0` hacia `R1-CORE`. |
| 🏷️ **VLANs y Trunking 802.1Q** | Segmentación en VLANs `10` (`VENTAS`), `20` (`SOPORTE`) y `30` (`ADMIN`), con enlaces troncales permitiendo únicamente `10,20,30`. |
| 🔗 **EtherChannel (LACP)** | Enlace agregado `Po1` en modo activo (`channel-group 1 mode active`) entre `SW1-DIST` y `SW2-DIST` usando `Gi0/1 - Gi0/2`. |
| 🧭 **Router-on-a-Stick (ROAS)** | Enrutamiento inter-VLAN centralizado en `R1-CORE` mediante subinterfaces `Gi0/0.10`, `Gi0/0.20` y `Gi0/0.30`. |

---

## 📊 Direccionamiento IP, Plan de VLANs y Hosts

### 🏷️ VLANs y Gateways (`R1-CORE`)

| 🏷️ VLAN | 📌 Nombre | 🌐 Dirección de Red | 📐 Máscara | 🚪 Gateway (`R1-CORE`) |
| :---: | :--- | :--- | :--- | :--- |
| **10** | `VENTAS` | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` (`Gi0/0.10`) |
| **20** | `SOPORTE` | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` (`Gi0/0.20`) |
| **30** | `ADMIN` | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` (`Gi0/0.30`) |

### 🖥️ Hosts (VPCS)

| 💻 Host | 🏷️ VLAN | 🌐 Dirección IP | 🚪 Gateway | 🔌 Switch y Puerto |
| :--- | :---: | :--- | :--- | :--- |
| `PC1` | **10** (`VENTAS`) | `192.168.10.10/24` | `192.168.10.1` | `SW3-ACC` (`Gi0/2`) |
| `PC2` | **20** (`SOPORTE`) | `192.168.20.10/24` | `192.168.20.1` | `SW3-ACC` (`Gi0/3`) |
| `PC3` | **30** (`ADMIN`) | `192.168.30.10/24` | `192.168.30.1` | `SW4-ACC` (`Gi0/2`) |
| `PC4` | **10** (`VENTAS`) | `192.168.10.11/24` | `192.168.10.1` | `SW4-ACC` (`Gi0/3`) |

---

## 👑 Plan STP y Prioridades Esperadas

| 🏷️ VLAN | 🥇 Root Primary (`24576 + VLAN`) | 🥈 Root Secondary (`28672 + VLAN`) | 📦 Resto (`32768 + VLAN`) |
| :---: | :--- | :--- | :--- |
| **10** | `SW1-DIST` (`24586`) | `SW2-DIST` (`28682`) | `SW3-ACC`, `SW4-ACC` (`32778`) |
| **20** | `SW1-DIST` (`24596`) | `SW2-DIST` (`28692`) | `SW3-ACC`, `SW4-ACC` (`32788`) |
| **30** | `SW2-DIST` (`24606`) | `SW1-DIST` (`28702`) | `SW3-ACC`, `SW4-ACC` (`32798`) |

> [!NOTE]
> **Nota de diseño:** `R1-CORE` se conecta únicamente a `SW1-DIST`. Si `SW1-DIST` falla, STP converge y mantiene la comunicación dentro de cada VLAN a través de `SW2-DIST`, pero se pierde el enrutamiento inter-VLAN al no contar con redundancia de gateway (como HSRP) en este escenario.

---

## 🔌 Resumen de Cableado y Enlaces

| Origen | Puerto | Destino | Puerto | Tipo de Enlace |
| :--- | :--- | :--- | :--- | :--- |
| `R1-CORE` | `Gi0/0` | `SW1-DIST` | `Gi0/0` | Trunk 802.1Q (ROAS + PortFast Trunk) |
| `SW1-DIST` | `Gi0/1 - Gi0/2` | `SW2-DIST` | `Gi0/1 - Gi0/2` | Trunk 802.1Q en `Po1` (LACP Active) |
| `SW1-DIST` | `Gi0/3` | `SW3-ACC` | `Gi0/0` | Trunk 802.1Q (`10,20,30`) |
| `SW1-DIST` | `Gi1/0` | `SW4-ACC` | `Gi0/0` | Trunk 802.1Q (`10,20,30`) |
| `SW2-DIST` | `Gi0/3` | `SW3-ACC` | `Gi0/1` | Trunk 802.1Q (`10,20,30`) |
| `SW2-DIST` | `Gi1/0` | `SW4-ACC` | `Gi0/1` | Trunk 802.1Q (`10,20,30`) |
| `SW3-ACC` | `Gi0/2` | `PC1` | `e0` | Acceso VLAN 10 (PortFast) |
| `SW3-ACC` | `Gi0/3` | `PC2` | `e0` | Acceso VLAN 20 (PortFast) |
| `SW4-ACC` | `Gi0/2` | `PC3` | `e0` | Acceso VLAN 30 (PortFast) |
| `SW4-ACC` | `Gi0/3` | `PC4` | `e0` | Acceso VLAN 10 (PortFast) |

---

## 🔍 Comandos Clave de Verificación

```ios
show spanning-tree vlan 10
show spanning-tree root
show spanning-tree summary
show spanning-tree interface g0/2 portfast
show etherchannel summary
show interfaces trunk
show ip interface brief
```
