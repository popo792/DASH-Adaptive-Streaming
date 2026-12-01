# DASH-Adaptive-Streaming
A local MPEG-DASH streaming testbed on Linux namespaces that compares dash.js throughput, BOLA and dynamic ABR under emulated bandwidth conditions.


How to set up the testbed, run the player, and reproduce the 27-session experiment.

## Requirements

- **Linux** (Ubuntu 22.04 or 24.04). The project uses Linux network namespaces and `tc`, so it does not run natively on Windows or macOS.
  - On Windows, use **WSL 2** (not WSL 1) or an Ubuntu virtual machine (VirtualBox or VMware).
- `sudo` (root) access.
- About 1 GB of free disk space.
- Internet access for the one-time install step only.

## 1. Windows only: set up WSL 2

1. Open PowerShell as Administrator and run:
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```
   Restart when asked, then open "Ubuntu 24.04" from the Start menu and create a username and password.
2. Check that Ubuntu runs under WSL **2**:
   ```powershell
   wsl -l -v
   ```
   If the VERSION column shows 1, convert it with `wsl --set-version Ubuntu-24.04 2`. Network namespaces do not work on WSL 1.
3. Copy the project into the Linux file system. Do not run it from `/mnt/c/...`.
   ```bash
   cp -r "/mnt/c/Users/<you>/<path-to>/dash-abr-project" ~/
   ```

If `ip netns` or `tc` commands still fail under WSL 2, use an Ubuntu virtual machine instead. The steps below are the same.

## 2. Set up the project

Run every command from the project folder:

```bash
cd ~/dash-abr-project
```

**Install the dependencies (once).** This installs FFmpeg, Nginx, iproute2, ethtool, Python 3, OpenSSL and Google Chrome:
```bash
sudo bash setup/install_deps.sh
```

**Encode the video (once, 3 to 10 minutes).** With no argument, the script generates a 4-minute test video. It produces 5 qualities (300 to 4000 kbps) in 4-second segments, plus the DASH manifest, in `media/www/dash/`:
```bash
bash media/encode.sh
```
To use your own video instead, run `bash media/encode.sh /path/to/video.mp4`.

**Build the network.** This creates three namespaces: `dash-server` (192.168.10.10), `dash-router` and `dash-client` (10.0.0.10):
```bash
sudo bash network/topology_up.sh
```
Expected last line: `[+] Topology is up: 10.0.0.10 can reach 192.168.10.10 through the router`.

**Start the Nginx origin server.** It serves HTTP/1.1 on port 80 and HTTP/2 with TLS on port 443:
```bash
sudo bash server/start_server.sh
```

## 3. Run the player manually

Use three terminals, all in the project folder.

1. Start the event collector. It also serves the player page:
   ```bash
   sudo ip netns exec dash-client python3 client/collector.py
   ```
2. Apply a bandwidth trace. The choices are `stable`, `stepdown` or `oscillating`:
   ```bash
   sudo bash network/replay_trace.sh network/traces/stepdown.trace
   ```
3. Open the player in Chrome inside the client namespace:
   ```bash
   sudo -E bash client/open_player.sh
   ```
   Choose an ABR rule and a protocol, then click **Start session**. The session log is saved to `results/raw/`.

On Windows, the Chrome window appears only on Windows 11 (WSLg).

## 4. Reproduce the experiment

**Run the full matrix.** This is 3 ABR rules (throughput, BOLA, dynamic) × 3 bandwidth traces × 3 runs = 27 sessions, about 2 hours in total. It runs headless Chrome automatically and finishes by printing the results table:
```bash
sudo python3 experiments/run_experiments.py
```

To check that everything works first, run one short session (about 1 minute):
```bash
sudo python3 experiments/run_experiments.py --abr bola --traces stable --runs 1 --max-seconds 30
```

**Analyse the results again at any time.** This writes `results/per_run_metrics.csv` and `results/summary.csv`:
```bash
python3 experiments/analyze.py
```
QoE = average bitrate (kbps) − 100 × rebuffer seconds − 20 × switches. To change the weights, use `--w-stall` and `--w-switch`.

**Rebuild the report figures and PDF (optional).** This needs Python's `matplotlib`:
```bash
python3 report/make_figures.py
python3 report/build_report.py --chrome /usr/bin/google-chrome
```

Your numbers will differ slightly from those in `results/`, because they depend on the machine.

## 5. Shut down

```bash
sudo bash server/stop_server.sh
sudo bash network/topology_down.sh
```
