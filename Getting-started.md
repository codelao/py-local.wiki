# Usage
## Getting current local IPv4 address:
```
from py_local import ipv4

current_ipv4 = ipv4()
print(current_ipv4)
```
*Output example:*
```
192.168.18.231
```

## Getting current local IPv6 address:
```
from py_local import ipv6

current_ipv6 = ipv6()
print(current_ipv6)
```
*Output example:*
```
dd87::8729:b648:3f86:c5j9
```

## Getting current active Wi-Fi or Ethernet interface:
```
from py_local import iface

current_interface = iface()
print(current_interface)
```
*Output example:*
```
wlan0
```

## Getting status of network interface:
Outputs the status of provided interface (`True` - active, `False` - inactive)
```
from py_local import status

interface_status = status('wlan2')
print(interface_status)
```
*Output example:*
```
False
```
---
```
from py_local import iface, status, ipv4

current_interface = iface()
interface_status = status(current_interface)
print(interface_status)
current_ipv4 = ipv4()
print('Local IP:', current_ipv4)
```
*Output example:*
```
True
Local IP: 192.168.18.231
```

# Notes
py-local is not currently available on Windows. It will be integrated there after a few updates. I'm also working on optimization. I'm also working on optimization now, so don't forget to check latest updates for better experience using py-local!