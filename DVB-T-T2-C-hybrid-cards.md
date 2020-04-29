Changing between dvb systems on hybrid cards.

Debian 8 Jessie (2015) and higher; Ubuntu 16.04 and later (at least up to 20.04):

```
apt-get install dvb-tools
dvb-fe-tool --set-delsys=DVBC/ANNEX_A
```