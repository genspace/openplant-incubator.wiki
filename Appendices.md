## Connect To Raspberry Pi

Long way to get RPi ip address.

```
ip a 
#looks for wlp and get ip addr & look up cidr address lookup 
sudo nmap -sP {ip-addr-network}/{bits}
ssh pi@{ip-address} 
```

The short way

```
#Get reference ip address: 000.000.0.000/00 is the format
ip a | grep "wlp" \
| grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}/[0-9]{2}\b"

#Change to get general ip address for the network
#000.000.0.1/00 is the usual format
#Replace the placeholder below with the general ip address
sudo nmap -sP {ip-address} | grep "raspberrypi" \
 | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b

#The result of the call of the RPi's ip address
ssh pi@{ip-address} 
```