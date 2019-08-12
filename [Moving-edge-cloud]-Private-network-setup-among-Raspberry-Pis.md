# Introduction
In this project, a moving edge cloud is built by multiple Raspberry Pis. To save energy, Raspberry Pis are directly connected without a hub, switch, or router. For this, we designed a private network. 

# Design private network
Private network information
* IP: 192.168.128.1 ~ 254
* Netmask: 255.255.255.0
* Gateway: 192.168.128.1
* Nameserver: 192.168.128.1

To setup the private network, `/etc/dhcpcd.conf` on master and worker nodes is modified.

# Setup private network

**Manager Node**
* IP: 192.168.128.1
* Netmask: 255.255.255.0
* Nameserver: 192.168.128.1

```
interface eth1
static ip_address=192.168.128.1/24
static domain_name_servers=192.168.128.1
```

**Worker Node 1**
* IP: 192.168.128.2
* Netmask: 255.255.255.0
* Gateway: 192.168.128.1
* Nameserver: 192.168.128.1

```
interface eth0
static ip_address=192.168.128.2/24
static routers=192.168.128.1
static domain_name_servers=192.168.128.1
```

**Worker Node _x_**
* IP: 192.168.128.(_x_+1)
* Netmask: 255.255.255.0
* Gateway: 192.168.128.1
* Nameserver: 192.168.128.1

```
interface eth0
static ip_address=192.168.128.x+1/24
static routers=192.168.128.1
static domain_name_servers=192.168.128.1
```