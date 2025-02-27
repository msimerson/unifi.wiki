- Hardware: Raspberry Pi 5B with WaveShare 26848 PCIe card
- Date: 2025-02-26
- Service: Quantum 940/940 Mbps
- FreeBSD doesn't have support for the built-in NIC or WiFi
- Ubuntu Trixie sees the PCIe card (lspci) but attempts to enable it failed


## pi5b - FreeBSD 14 - Ethernet PCIe

```
@pi5:~ # speedtest-go -s 8864
✓ ISP: 174.21.67.56 (CenturyLink) [47.6901, -122.3747] 
✓ Test Server: [8864] 0.00km Seattle, WA by CenturyLink
✓ Latency: 3.039572ms Jitter: 259.578µs Min: 2.677445ms Max: 3.574334ms
✓ Download: 890.08 Mbps (Used: 1137.17MB) (Latency: 9ms Jitter: 3ms Min: 2ms Max: 15ms)
✓ Upload: 672.70 Mbps (Used: 823.94MB) (Latency: 8ms Jitter: 4ms Min: 3ms Max: 17ms)
```

---

## pi5b - Raspberry OS - Ethernet

```
root@pi5:~# speedtest --server 1782
Testing from CenturyLink (174.21.67.56)...
Hosted by Comcast (Seattle, WA) [9.86 km]: 4.633 ms
Download: 739.22 Mbit/s
Upload: 0.42 Mbit/s
```
---

## pi5b - Raspberry OS - Ethernet PCIe

```
root@pi5:~# speedtest --server 1782
Testing from CenturyLink (174.21.67.56)...
Hosted by Comcast (Seattle, WA) [9.86 km]: 6.025 ms
Download: 738.67 Mbit/s
Upload: 0.42 Mbit/s
```

---

## pi5b - Ubuntu trixie - WiFi (1x1, WiFi 5)

```
root@pi5:~# speedtest --server 8864
Testing from CenturyLink (174.21.67.56)...
Hosted by CenturyLink (Seattle, WA) [9.86 km]: 13.355 ms
Download: 60.08 Mbit/s
Upload: 66.57 Mbit/s
```

---

## pi5b - Ubuntu trixie - Ethernet

```
root@pi5:~# speedtest --server 8864
Testing from CenturyLink (174.21.67.56)...
Hosted by CenturyLink (Seattle, WA) [9.86 km]: 9.409 ms
Download: 712.21 Mbit/s
Upload: 762.57 Mbit/s
```