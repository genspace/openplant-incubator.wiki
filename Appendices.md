## Connect To Raspberry Pi

Find the address with the first line then ssh into the pi.

```
ip a | grep "wlp" | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}/[0-9]{2}\b" | xargs sudo nmap -sP | grep "raspberrypi"
ssh pi@{ip-address}
```