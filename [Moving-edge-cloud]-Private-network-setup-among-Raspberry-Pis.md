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

**References**
* 서브넷팅이란? - IPv4 Subnetting. Available online: https://server-talk.tistory.com/46 (Accessed on 12 Aug 2019)
* 서브넷 계산기로 IP범위 확인. Available online: https://handyhelper.tistory.com/43 (Accessed on 12 Aug 2019)
* 크로스 케이블을 이용한 컴퓨터 직접 연결. Available online: https://itblog.lazyig.com/152 (Accessed on 12 Aug 2019)
* PC두대 랜선 다이렉트 연결. Available online: https://pistris.tistory.com/2 (Accessed on 12 Aug 2019)
* 라즈베리파이 유선랜 ip 고정 할당 설정. Available online: https://altongmon.tistory.com/637 (Accessed on 12 Aug 2019)
* How to Setup a Raspberry Pi Static IP Address. Available online: https://pimylifeup.com/raspberry-pi-static-ip-address/ (Accessed on 12 Aug 2019)