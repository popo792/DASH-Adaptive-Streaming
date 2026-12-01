AI-Use Disclosure

Project: Adaptive Bitrate Video Streaming with DASH: Throughput- vs Buffer-Based ABR
Course: CS3001 Computer Networks, Section BCS-5J

Summary

This project was built with substantial help from an AI assistant: **Claude (Anthropic), used through
Claude Code**. The AI wrote the implementation and drafted the demo video.

The proposal (Section 6) stated that AI would only be used to structure the proposal and to draft the
addressing plan, and that all code would be written by the team. That plan changed during the
project upon realization of what the project actually required the team to do.

What the AI produced

| Area | Files | What the AI did |
|---|---|---|
| Network topology | `network/topology_up.sh`, `topology_down.sh`, `config.sh` | Wrote the namespace, veth, addressing, routing and offload set-up from the addressing plan in the proposal |
| Bandwidth emulation | `network/replay_trace.sh`, `network/traces/*.trace` | Wrote the `tc` TBF trace player and chose the three trace patterns |
| Media pipeline | `media/encode.sh` | Wrote the FFmpeg 5-tier ladder and DASH packaging script |
| Origin server | `server/nginx.conf.template`, `start_server.sh`, `stop_server.sh` | Wrote the Nginx configuration (MIME types, CORS, HTTP/1.1 and HTTP/2) |
| Player | `client/player/index.html`, `player.js`, `style.css` | Wrote the dash.js client, ABR rule selection and event reporting |
| Event collector | `client/collector.py`, `client/open_player.sh` | Wrote the collector / backend listener |
| Experiments | `experiments/run_experiments.py`, `experiments/analyze.py` | Wrote the 3x3x3 test automation and the metric/QoE analysis |
| Demo video | `demo/` | Built the 2–3 minute video with HyperFrames (HTML rendered to video) and recorded the player footage in it with Playwright |
| Debugging | – | Found and fixed problems during testing: segmentation offloads freezing TCP under tc, dash.js's 20 s fragment timeout, and Chrome's 64 KB keepalive limit |

dash.js 4.7.4 (BSD-3-Clause), FFmpeg, Nginx, Linux `tc` and Wireshark are third-party open-source tools;
the AI configured and used them but did not write them.

What the team did
| Area | Files | What the AI did |
|Results | results/ | Ran all 27 sessions in Linux environment and generated the CSV files and charts |
| Packet captures | captures/*.pcapng, captures/screenshots/*.png | Captured the traffic with dumpcap, opened it in Wireshark and annotated the screenshots |
| Documentation | README.md, ARCHITECTURE.md, this file | Wrote the documents |
| Technical report | report/ | Drafted the report text, tables and figures from the measured results |
- Yahya Salman (24k-0637):
- Abdullah Kamran (24k-0612):
- Yahya Asgher (24k-0951):

Verification

All results in the report come from running the code in this repository; nothing was typed in by
hand. The raw logs for every session are in `results/raw/`, and `python3 experiments/analyze.py`
recomputes every number in `results/summary.csv` from them. The README explains how to reproduce the
whole experiment.
