---
tags: "BaSe Protokolle"
up: "BaSe Protokolle"
---

das updaten der SBC-Firmware auf dem BaSe via pyupdi funktioniert nicht mehr, wenn die entsprechende serielle Schnittstelle schon einmal aktiviert war. Beispielsweise

```
pyupdi.py -d tiny816 -c /dev/ttyS1 -f /home/maxi/base/sbc_interface/sbc_fw_uploads/BaSe_SBC.hex #funktioniert
sudo python3 ~/base/sbc_interface/sbc_uart_finder.py # gibt ttyS1 als Kommunikationsschnittstelle zurück
pyupdi.py -d tiny816 -c /dev/ttyS1 -f /home/maxi/base/sbc_interface/sbc_fw_uploads/BaSe_SBC.hex #funktioniert nicht mehr
sudo python3 ~/base/sbc_interface/sbc_uart_finder.py # gibt immer noch ttyS1 als Kommunikationsschnittstelle zurück

sudo reboot
pyupdi.py -d tiny816 -c /dev/ttyS1 -f /home/maxi/base/sbc_interface/sbc_fw_uploads/BaSe_SBC.hex #funktioniert
```
