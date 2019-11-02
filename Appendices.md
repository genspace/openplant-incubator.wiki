## Connect To Raspberry Pi

```
ip a | grep "wlp" | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}/[0-9]{2}\b" | xargs sudo nmap -sP | grep "raspberrypi"
ssh pi@{ip-address}
```