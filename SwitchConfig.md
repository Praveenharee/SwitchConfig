
## 1. Initial Setup & Security

Before configuring VLANs, you must secure the management plane of the switch.

|**Task**|**Command**|
|---|---|
|**Enter Config Mode**|`enable` → `configure terminal`|
|**Set Hostname**|`hostname [Name]`|
|**Enable Password**|`enable secret [Password]`|
|**Console Password**|`line con 0` → `password [Pass]` → `login`|
|**VTY (SSH/Telnet)**|`line vty 0 15` → `password [Pass]` → `login`|
|**Disable DNS Lookup**|`no ip domain-lookup` (prevents typos hanging the CLI)|

---

## 2. VLAN Management

Creating the logical broadcast domains.

| **Task**            | **Command**                                                  |
| ------------------- | ------------------------------------------------------------ |
| **Create VLAN**     | `vlan [ID]`                                                  |
| **Name VLAN**       | `name [Name]`                                                |
| **Management IP**   | `interface vlan [ID]` → `ip address [IP] [Mask]` → `no shut` |
| **Default Gateway** | `ip default-gateway [Router_IP]`                             |
| **Delete VLAN**     | `no vlan [ID]`                                               |
## 3. Port Configuration (Access & Trunk)

Connecting users and other network devices.

### Access Ports (End Devices)


```
interface FastEthernet 0/1
 switchport mode access
 switchport access vlan [ID]
 spanning-tree portfast          (speeds up connection for PCs)
 no shutdown
```

### Trunk Ports (Switch-to-Switch/Router)


```
interface GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan [ID,ID,ID]
 switchport trunk native vlan [ID]
 no shutdown
```

### Range Configuration (Bulk Changes)

- **Command:** `interface range f0/1 - 22, g0/1 - 2`
    

---

## 4. Verification & Troubleshooting

These are the most used commands to "see" what is happening inside the switch.

|**Command**|**What it tells you**|
|---|---|
|**`show vlan brief`**|Which ports are in which VLAN.|
|**`show interfaces trunk`**|Active trunk links and allowed VLANs.|
|**`show ip interface brief`**|Status/IP of your Management VLANs.|
|**`show interfaces status`**|Speed, duplex, and VLAN of every port.|
|**`show mac address-table`**|Which device MAC is on which port.|
|**`show running-config`**|The current configuration in RAM.|

---

## 5. Maintenance Commands

| **Task**            | **Command**                                            |
| ------------------- | ------------------------------------------------------ |
| **Save Config**     | `write memory` OR `copy running-config startup-config` |
| **Erase Config**    | `write erase` → `reload`                               |
| **Clear MAC Table** | `clear mac address-table dynamic`                      |
| **Check Version**   | `show version`                                         |

---

## 6. Port Security (Optional but Recommended)

Prevents unauthorized devices from plugging into your wall jacks.


```
interface FastEthernet 0/5
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```
