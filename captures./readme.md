Packet captures

Captured with `dumpcap` inside the namespaces while the player streamed through the testbed, then opened in
Wireshark. Every capture can be opened directly in Wireshark (File > Open).

| File | Captured on | Session | What it shows | Useful display filter |
|---|---|---|---|---|
| `01_http1_dash_session.pcapng` | `cli-eth0` (client) | BOLA, oscillating trace, HTTP/1.1, 30 s of video | TCP handshake to 192.168.10.10:80, the MPD request with `application/dash+xml` and the CORS headers, then one GET per init/media segment on keep-alive connections | `http` |
| `02_http2_tls_session.pcapng` | `cli-eth0` (client) | throughput, stable trace, HTTP/2, 20 s of video | TLS 1.3 handshake to port 443 with ALPN `h2`, then HTTP/2 HEADERS/DATA frames, one stream per segment. The TLS keys are embedded in the file, so Wireshark decrypts it with no setup | `tls.handshake.type==1 \|\| tls.handshake.type==2 \|\| http2.type==1` |
| `03_router_bottleneck_stepdown.pcapng` | `rtr-cli` (router, bottleneck egress) | throughput, step-down trace, HTTP/1.1, 110 s of video; first 600 bytes of each packet. Recorded in a separate run that was also filmed for the demo video (not one of the 27 measured sessions) | before the 5 to 1 Mbit/s drop (59.2 s into the capture) the player requests `chunk-4`/`chunk-3`; after it, dash.js abandons `chunk-3-00019`, re-requests it as `chunk-1-00019`, and moves to `chunk-0` from segment 21 | `http.request.uri matches "chunk-[0-4]-"` |
| `04_client_player_and_collector.pcapng` | `lo` (client) | same session as 01 | the player page load from the collector and the `POST /api/events` batches with their JSON body | `http.request.method=="POST" \|\| http.response` |
| `02_sslkeylog.txt` | – | – | the TLS session keys of 02 (also embedded in the pcapng) | – |

Annotated screenshots of each capture are in `screenshots/`; the numbered red boxes are explained under each image.

How they were taken

```bash
example: the bottleneck capture on the router while one experiment session runs
sudo ip netns exec dash-router dumpcap -i rtr-cli -s 600 -w captures/03_router_bottleneck_stepdown.pcapng
```

For the HTTP/2 capture Chrome wrote its TLS keys to a file (`SSLKEYLOGFILE`), and the keys were embedded into
the capture with `editcap --inject-secrets tls,02_sslkeylog.txt`.
