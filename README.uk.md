[English](README.md) | **Українська**

# Корпоративна мережа — Етап 2: Міграція на SSHv2 та L2/L3 Hardening

![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco)
![Status](https://img.shields.io/badge/Stage-02%20Completed-success?style=flat-square)

## Навігація по серії та передумови
* **Попередній етап (передумова):** [corp-net-01-core-segmentation](https://github.com/YOUR_USERNAME/corp-net-01-core-segmentation) (Базова сегментація та DHCP)
* **Поточний етап:** `corp-net-02-ssh-l2-l3-hardening` (Відмова від Telnet, SSHv2, L2 Hardening та Extended ACL)
* **Наступний етап:** `corp-net-03-nat-dmz-monitoring` *(У розробці)*

---

## Опис проєкту
На цьому етапі виконується посилення безпеки (hardening) корпоративної мережі з Етапу 1. Незахищений протокол `Telnet` повністю вимкнено та замінено на `SSHv2` із доступом виключно з підмережі адміністраторів (`Admins`). Усунено вразливості канального рівня (L2) за допомогою `Port Security`, `DHCP Snooping` та зміни `Native VLAN`, а міжвлановий трафік обмежено за допомогою розширених списків доступу (`Extended ACL`).

## Топологія мережі
![Топологія мережі](topology/network-topology.png)

## План IP-адресації та VLAN

| VLAN ID | Назва сегмента | Підмережа (CIDR) | Шлюз (Gateway) | Пристрої та призначення |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `Admins` | `10.10.10.0/24` | `10.10.10.1` | `Admin-PC1`, `Admin-PC2` (повний доступ та управління по SSH) |
| **20** | `Users` | `10.10.20.0/24` | `10.10.20.1` | `User-PC1`, `User-PC2` (доступ лише до HTTP/DNS) |
| **30** | `Servers` | `10.10.30.0/24` | `10.10.30.1` | `Web-DNS-Server` (`10.10.30.10`), `Syslog-NTP-Server` (`10.10.30.11`) |
| **99** | `Management` | `10.10.99.0/24` | `10.10.99.1` | SVI комутатора `SW1` (`10.10.99.2/24`) — інтерфейс управління SSHv2 |
| **999** | `Blackhole` | Без IP | Немає | Вільні порти (`shutdown`) та Native VLAN на транках |

---

## Матриця політик безпеки

| Механізм безпеки | Рівень / Пристрій | Опис налаштування | Від якої загрози захищає |
| :--- | :--- | :--- | :--- |
| **SSHv2 та заборона Telnet** | L7 / `R1`, `SW1` | RSA 2048 біт, `ip ssh version 2`, `transport input ssh`, `login local` | Перехоплення облікових даних (sniffing) та атаки MitM у відкритому тексті |
| **VTY `access-class`** | L3 / `R1`, `SW1` | Standard ACL дозволяє вхід на `line vty 0 15` лише з `10.10.10.0/24` | Несанкціоноване підключення до управління з мережі користувачів |
| **Port Security** | L2 / `SW1` | `sticky MAC`, ліміт `2` адреси, режим `restrict` на `Fa0/1–4` | Підключення сторонніх пристроїв та MAC Flooding (переповнення CAM-таблиці) |
| **DHCP Snooping** | L2 / `SW1` | Увімкнено для VLAN `10,20`; `G0/1` — `trusted`, клієнтські порти — `untrusted` | Підміна DHCP-сервера (Rogue DHCP) та атаки DHCP Spoofing |
| **Зміна Native VLAN** | L2 / `SW1` | Native VLAN на транку `G0/1` змінено з `1` на карантинний `999` | Атаки VLAN Hopping (подвійне тегування 802.1Q) |
| **Extended ACL (`USERS_FILTER`)** | L3 / `R1` | На вхід `G0/0/0.20`: дозволяє `HTTP (80)` і `DNS (53)` до `10.10.30.10`; блокує `Admins`, `Management` та решту | Горизонтальне переміщення (lateral movement) і доступ до адмін-сегментів |

*Повні файли конфігурацій знаходяться в папці [`configs/`](configs/) (`router-r1.cfg` та `switch-sw1.cfg`).*

---

## Докази верифікації

### 1. Відмова у підключенні по Telnet (`telnet 10.10.99.2`)
![Telnet Refused](screenshots/telnet-refused.png)

### 2. Успішне підключення по SSHv2 (`ssh -l admin 10.10.99.2` / `show ip ssh`)
![SSH Verification](screenshots/ssh-verification.png)

### 3. Статус Port Security (`show port-security`)
![Port Security](screenshots/port-security.png)

### 4. Таблиця прив'язок DHCP Snooping (`show ip dhcp snooping binding`)
![DHCP Snooping](screenshots/dhcp-snooping.png)

### 5. Лічильники спрацювань Extended ACL (`show access-lists`)
![ACL Counters](screenshots/acl-counters.png)