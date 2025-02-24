Welcome to the unifi wiki!

## NIC Info

### RealTek

My FreeBSD 14 file server has a Realtek 8168/8111 adapter on the motherboard. When connected directly to my fiber ONT, it can't even saturate the 940 Mbps pipe:

```
✓ ISP: 174.21.153.190 (CenturyLink) [47.6901, -122.3747] 
✓ Found 20 Public Servers

✓ Test Server: [10162] 242.26km Portland, OR (United States) by CenturyLink
✓ Latency: 6.300092ms Jitter: 517.093µs Min: 5.897384ms Max: 7.762002ms
✓ Packet Loss Analyzer: Running in background (<= 30 Secs)
✓ Download: 841.82 Mbps (Used: 1072.74MB) (Latency: 55ms Jitter: 135ms Min: 5ms Max: 461ms)
✓ Upload: 570.11 Mbps (Used: 708.39MB) (Latency: 12ms Jitter: 2ms Min: 7ms Max: 14ms)
✓ Packet Loss: N/A
```

Yes, I tried more than once, with comparable results each time.

### Intel Pro/1000

I happened to have an old Intel PCI card sitting around so I dropped it in:

```
✓ ISP: 174.21.141.114 (CenturyLink) [47.6137, -122.3104] 
✓ Found 1 Specified Public Server(s)

✓ Test Server: [8864] 0.00km Seattle, WA by CenturyLink
✓ Latency: 3.55837ms Jitter: 298.94µs Min: 2.925222ms Max: 3.886655ms
✓ Packet Loss Analyzer: Running in background (<= 30 Secs)
✓ Download: 913.26 Mbps (Used: 1142.37MB) (Latency: 11ms Jitter: 8ms Min: 4ms Max: 35ms)
✓ Upload: 732.48 Mbps (Used: 854.50MB) (Latency: 20ms Jitter: 14ms Min: 4ms Max: 56ms)
✓ Packet Loss: N/A
```

That is substantially better.

### Intel X550

I just ordered this card and I'll test after it arrives.

