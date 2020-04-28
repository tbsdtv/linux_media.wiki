Changing between dvb systems on hybrid cards:

```
apt-get install dvb-fe-tool
dvb-fe-tool --set-delsys=DVBC/ANNEX_A
```

Ubuntu 18.04:

```
apt-get install dvb-tools
dvb-fe-tool --set-delsys=DVBC/ANNEX_A
```