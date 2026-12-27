# pythontcpdumplistcountryip

Captures 10 incoming packets with `tcpdump`, lists the different source addresses, and looks up the country of each at [ip-api.com](http://ip-api.com).

| Script | State |
|---|---|
| `tcpdumpcounrtyip.py` | the one to use. Change `PortB` in it to your network interface, for example `eth0` |
| `TCPDUMP_Show_Country_IP.py`, `2tcpdumpcounrtyip.py` | unfinished: `tcpdump` starts without its options, so it does not stop after 10 packets |

Needs Linux with Python 3, `tcpdump` and administrator rights:

```bash
sudo python3 tcpdumpcounrtyip.py
```

The addresses it finds are sent to ip-api.com, without encryption. The scripts leave out one address, `54.228.158.66`; change it if you need to.
