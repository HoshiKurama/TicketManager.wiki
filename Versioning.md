


# General Information
Tables listed below use this legend:
- **✓✓**: Targeted compatibility
- **✓**: Confirmed compatibility
- **?**: Unknown/Untested compatibility. Use at own risk
- (empty): Incompatible

Recent versions follow Semantic Versioning 2.0.0, or _Major.Minor.Patch_:
* **Major:** Incompatible API changes
* **Minor:** Functionality added in a backwards-compatible manner
* **Patch:** Backwards-compatible bug fixes.  

TicketManager assumes no compatibility for platform mismatches between the server and the plugin target platform.


#  Plugin / Minecraft Compatibility

### Paper
|  | **Minimum Java Version** | **Minecraft Version** |  |  |  |  | 
| --- | --- | --- | --- | --- | --- | --- | 
| **Plugin Version** |  |  1.16.x | 1.17.x | 1.18 - 1.18.1  |  1.18.2 | 1.19+ |
| `8.2.2`+ | 17 |  |  |  | ✓ | ✓✓ | 
| `8.0.0` to `8.2.1` | 17 |  |  |  | ✓✓ | ✓ | 
| `6.1.2` to `7.0.1` | 17 |  |  | ✓✓ |  |  | 
| `4.1.0` to `6.1.1` | 16 |  | ✓✓ |  |  |  | 
| `2.0.0` to `4.0.1` | 11 | ✓✓ |  |  |  |  | 

### Spigot
|  | **Minimum Java Version** | **Minecraft Version** |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| **Plugin Version** |  |  1.16.x | 1.17.x | 1.18 - 1.18.1  |  1.18.2 | 1.19 |
| `8.2.2`+ | 17 |  |  |  | ✓ | ✓✓ | 
| `8.0.0` to `8.2.1` | 17 |  |  |  | ✓✓ | ✓ |
| `6.1.2` to `7.0.1` | 17 |  |  | ✓✓ | ✓ | ✓ |
| `4.1.0` to `6.1.1` | 16 |  | ✓✓ |  |  |  |
| `2.0.0` to `4.0.1` | 11 | ✓✓ |  |  |  |  |

### Velocity (Bridge)
|  | **Minimum Java Version** | **Velocity Version** |  |
| --- | --- | --- | --- |  
| **Plugin Version** |  | 3.0.0 - 3.1.2  | 4.0.0 |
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