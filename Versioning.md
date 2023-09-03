TicketManager assumes all compatibilities are met during runtime. That is, end-users are responsible for providing a proper operational environment. This page explains tabulates compatibility between:
1. the SE and server version
2. the PBE and proxy version
3. the SE and the PBE.

_Note: this page does not tabulate add-on information. Please follow instructions given by the add-on's repository or developer_

# Guide
All tables on this page utilize colour coding to denote compatibility. The table below illustrates this:

![](https://i.imgur.com/PyDeoyQ.png)

# SE / Server Compatibility
### ![](https://i.imgur.com/jQ9tKP0.png) Paper
![](https://i.imgur.com/yjJsifS.png)

### ![](https://i.imgur.com/pVqmhgo.png) Spigot
![](https://i.imgur.com/FkaN3Bj.png)

# PBE / Proxy Compatibility
### Velocity


### Waterfall


---
==== OLD ===

### Velocity (Bridge)
|  | **Minimum Java Version** | **Velocity Version** |  |
| --- | --- | --- | --- |  
| **Plugin Version** |  | 3.0.0 - 3.1.2  | 3.2.0 |
| `1.1`+ | 17 | ✓✓ |  |
| `8.1.0` | 17 | ✓✓ |  |

### Waterfall (Bridge)
|  | **Minimum Java Version** | **Waterfall Version** |  |
| --- | --- | --- | --- | 
| **Plugin Version** |  | 1.18-R0.1  | 1.19-R0.1+ |
| `1.1`+ | 17 | ✓ | ✓✓ |
| `8.1.0` | 17 | ✓✓ | ✓ |


# Plugin / Proxy Bridge Compatibility

### Velocity (Bridge)
|  | **Server Version** |  |  |
| --- | --- | --- | --- |
| **Bridge Version** | 8.1.0 | 8.2.0 - 8.5.0 | 9.0.0+ |
| `2.0`+ |  |  | ✓✓ |
| `1.1-1.3` | ✓ | ✓✓ |  |
| `8.1.0` | ✓✓ | ✓ |  |

### Waterfall (Bridge)
|  | **Server Version** |  |  |
| --- | --- | --- | --- |
| **Bridge Version** | 8.1.0 | 8.2.0 - 8.5.0 | 9.0.0+ |
| `2.0`+ |  |  | ✓✓ |
| `1.1-1.3` | ✓ | ✓✓ |  |
| `8.1.0` | ✓✓ | ✓ |  |

# Database Compatibility
Database versions work independently of plugin versions. The naming scheme comes from the version a new layout was first introduced. TicketManager can only read data from databases on the same version.
| Plugin Version | Database Version |
| --- | --- |
| `9.x.x` | V8 |
| `8.x.x` | V8 |
| `7.x.x` | V4 |
| `6.x.x` | V4 |
| `5.x.x` | V4 |
| `4.x.x` | V4 |
| `3.x.x` | V2 |
| `2.x.x` | V2 |
| `1.x.x` | V1 |