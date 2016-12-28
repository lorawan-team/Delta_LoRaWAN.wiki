##Place the gateway##

Place the gateway.
![](https://drive.google.com/uc?id=0B5wm_ZtwOnd6Y3BHeXgyZERReG8)

Make sure the UTP cable is connected.
![](https://drive.google.com/uc?id=0B5wm_ZtwOnd6U1NBeUZmQUdJd3M)

The gateway needs Power Over Ethernet. Connect the UTP cable of the gateway to the POE port in the POE adapter as shown below.
![](https://drive.google.com/uc?id=0B5wm_ZtwOnd6ek5hZGRMUTRSSU0)

Make sure the router is connected via UTP cable to the LAN port of the POE adapter. Make sure the POE adapter is connected to the power net.
![](https://drive.google.com/uc?id=0B5wm_ZtwOnd6ejcxMnlSOHlvX0U)

##Connect using ssh##
Command:
```ssh root@82.176.177.68 -p 522```

Password: ```Welkom123```

Browse to the right folder:
```cd Conduit-NodeJS-Server```

Start the gateway process:
```node index.js```


More info here: https://github.com/lorawan-team/Conduit-NodeJS-Server