Official Website:: https://easyminehub.org/

Live Demo: https://easyminehub.org/demo.html

中文: https://github.com/easyminehub/easyminehub/blob/main/README_Zh.md

Download: https://github.com/easyminehub/easyminehub/releases

# Easy MineHub

A powerful, self-hosted rig management system: web management (mobile-friendly), rigs running standard Ubuntu 21+ / Windows 10 / 11, supporting NVIDIA GPU and CPU mining.

Program, service, and directory names continue to use `minehub` (`minehub-server`, `minehub-agent`, Windows service `MineHubAgent`, `/opt/minehub`, etc.), allowing older versions to be upgraded directly via overwrite.

```
Browser (PC / Mobile) ──HTTPS──► Server minehub-server (Ubuntu Server, public network, default port 8443)
                                    ▲  WSS encryption + certificate fingerprint pinning + master key
                                    │
          LAN       Master minehub-agent (master, can also mine itself, Ubuntu or Windows)
                    9443/tcp rig connections, miner cache  9444/udp auto-discovery  3333-3399/tcp pool proxy
                    ▲  LAN WSS (LAN key verifies master identity)
             Worker rig minehub-agent (worker, initiates outbound connections to master only, opens no ports)

```

* Each LAN is a **Farm**, and each farm has one **Master**. All commands (flight sheets, overclocking, reboots, command execution, etc.) go to the master first, which then distributes them to rigs on the LAN.
* Rigs operate based on "desired state": if the server or master disconnects, rigs continue mining with their last applied configuration and will automatically resume after a reboot.
* Miner packages are hosted by the server (uploaded or via official download URLs). Each master downloads a package only once and caches it, while LAN rigs pull from the master.

## Features

|  |  |
| --- | --- |
| Rig List | Status, hashrate (displayed separately when mining with both CPU and GPU), per-CPU temp / usage and per-GPU temp / fan mini-boxes (color-coded by temp, customizable thresholds), power consumption (CPU / GPU / total), rejection rate (or acceptance rate) and shares per miner (CPU and GPU separated), uptime, NVIDIA driver version (optional); favorite rigs; "Compact" view (shows more rigs per screen, especially noticeable on mobile); search, tags, flight sheet categories, sorting; bulk actions for flight sheets / OC / tags, restart miner, start/stop mining, reboot / shutdown, execute commands, upgrade Agent |
| Rig Details | GPU table (model, VRAM capacity, GPU brand, VRAM brand and type, VBIOS, power limit range, core / memory temp, fan, power, core / memory clocks, 24-hour hashrate and fan sparklines per GPU, and current OC settings per GPU with individual GPU OC support), CPU temp / power (uses OpenHardwareMonitor on Windows), RAM / disk / network, hashrate / temp / power charts, miner logs and Agent logs, events, web remote terminal; automatically updates system hostname when renaming a rig |
| Flight Sheets | Coin → Wallet → Pool → Miner; a rig can run one CPU flight sheet and one GPU flight sheet simultaneously, or a single flight sheet can contain multiple miners (e.g., XMRig for CPU, lolMiner for GPU), with selectable mining devices per miner (CPU / GPU / both); manage by CPU / GPU / custom categories; optional routing through master pool proxy (XMR automatically uses `xmrig-proxy` to aggregate connections) |
| Multi-Farm | Migrate rigs from other farms (optionally including the master); sync wallets, flight sheets, OC templates, and settings from other farms |
| Miners | XMRig (including custom-compiled / no-fee builds), lolMiner, GMiner, Rigel, T-Rex, BzMiner, SRBMiner-MULTI, OneZeroMiner, and custom miners; one-click pull of official releases from GitHub. Custom miners support uploading an entire miner folder and mining via the included startup script (Windows `.bat` / Linux `.sh`) and config file |
| Overclocking | Power limit, core / memory offsets, locked core / locked memory clocks, fixed fan speed; uniform across all GPUs or per-GPU; configure individual GPUs on the rig details page; bulk apply via templates |
| Fan & Watchdog | Auto-fan (target temp, min / max speed, stop miner at critical temp); restart miner / reboot rig on low hashrate, reboot on dropped GPU |
| Accounts & Security | Multi-user with Admin / Farm Owner / Operator / Read-Only roles; two-factor authentication (TOTP); failed login bans; IP whitelist; login logs and operation audit logs |
| Alerts & Notifications | Offline (only triggers after master disconnects beyond the offline timeout; brief disconnects are ignored), hashrate drop, overheating, miner error, reboot, watchdog; Telegram, WeCom, DingTalk, ServerChan, Email, Webhook |
| Power Cost | Displays daily electricity cost on the Farm and "All Farms" pages after configuring electricity rate and wall power multiplier |
| Other | Chinese / English; mobile browser optimization; one-click install / uninstall |

## 1. Install Server (Ubuntu Server)

```bash
tar xzf minehub-server-<version>-linux-amd64.tar.gz      # Use linux-arm64 for ARM servers
cd minehub-server-<version>-linux-amd64
sudo bash install-server.sh                           # Default port 8443

```

Optional flags: `--port 443`, `--public-url [https://1.2.3.4:8443](https://1.2.3.4:8443)` (the server address used in agent install commands; defaults to the address used when accessing via browser).

Once installed, the script prints the web URL, initial admin credentials, and certificate fingerprint.

* **Ensure your cloud provider's security group / firewall allows this TCP port** (the script only configures `ufw` automatically).
* The server uses a self-signed certificate, so browsers will show a security warning on first visit. Verify that the SHA-256 certificate fingerprint shown in your browser matches the one printed during installation, then proceed. The master pins this certificate fingerprint when connecting to the server, so it is unaffected by self-signed certificates.
* After logging in, change your password under "My Account" first; enabling two-factor authentication is recommended.

Program files are located in `/opt/minehub-server`, and data is stored in `/var/lib/minehub` (back up this directory to back up your data). To upgrade: extract the new version and run `sudo bash install-server.sh` again; existing data is preserved.

## 2. Add a Farm and Master

1. In the web UI, go to **Farms** → **New Farm**.
2. Open the farm's **Settings**, copy the command under **Step 1: Install Master**, and run it on an always-on machine in your LAN:
* Ubuntu: Run as root (`curl ... | sudo bash -s -- --role master --farm <token>`)
* Windows: Run in an **Administrator** PowerShell window


3. The installation script waits for the master to connect to the server before exiting (up to 40 seconds); if it fails to connect, recent logs are printed directly. Within a few seconds, the master will appear in the rig list.

The master requires the following ports to be accessible within the LAN: `9443/tcp`, `9444/udp`, and pool proxy ports `3333-3399/tcp` (the install script automatically opens these in `ufw` / Windows Firewall).

Replacing the Master: Simply run the install command with the same farm token on the new machine. The old master will be replaced automatically, and rigs will auto-discover the new master.

### Installing Server and Master on the Same Machine

Yes, this is supported. Their directories (`/opt/minehub-server` vs. `/opt/minehub`, `/var/lib/minehub` vs. `/var/lib/minehub-agent`), services, and ports (`8443` vs. `9443/9444/3333-3399`) do not overlap, and uninstalling one does not affect the other. Install the server first, then run the "Install Master" command on the same machine.

* If your public IP is on your router (which forwards port `8443` to this machine), accessing your own public IP requires your router to support NAT loopback, otherwise the master will fail to connect. Replace `https://<public-IP>:8443` in the command with `[https://127.0.0.1:8443](https://127.0.0.1:8443)`, and append `--server [https://127.0.0.1:8443](https://127.0.0.1:8443)` to the end. The connection verifies the certificate fingerprint rather than the address, so it remains equally secure; the master's IP will appear as `127.0.0.1` in the web UI.
* If the public IP is assigned directly to this machine's network interface, the `9443/9444/3333-3399` ports opened by `ufw` will also be exposed to the public internet. While rigs require a LAN key to join, the pool proxy ports could be abused by outsiders as open relays. It is recommended to restrict access to your LAN only, e.g., `sudo ufw delete allow 3333:3399/tcp && sudo ufw allow from 192.168.1.0/24 to any port 3333:3399 proto tcp` (do the same for `9443/tcp` and `9444/udp`).
* If this machine is also mining, XMRig saturating the CPU can slow down the web UI and database; leave 1–2 threads free for XMRig when managing many rigs.

## 3. Add Rigs

Copy the rig installation command from the farm's **Settings** or via **Add Rig** on the rig list page, and run it on other machines in the same LAN. Rigs auto-discover the master via UDP broadcast; if across subnets or if broadcasts are blocked, the install command already embeds the master's address so rigs can connect directly.

When joining, rigs verify the master's identity using the LAN key to prevent LAN man-in-the-middle attacks.

### Bulk Provisioning Rigs via System Cloning (Disk Cloning / Diskless)

You can set up the OS and Agent on one machine first (joined to the farm with flight sheets configured), then clone the drive or create a diskless image for other machines. Although cloned systems carry the same Agent config (identical rig ID and key), the Agent distinguishes machines using **NIC MAC addresses**:

* The Agent records the network interfaces (and LAN IP) of the machine where it originally registered. When booting on another machine, if none of the NICs match, it discards the cloned identity and joins the farm as a **new rig**; if the NICs match, it remains the original rig. It falls back to checking the LAN IP only if no NICs can be read.
* The new rig automatically inherits the source rig's settings: flight sheets, OC, auto-fan, watchdog, tags, rig settings, and mining toggle. Its name increments sequentially (cloning `rig-01` produces `rig-02`, `rig-03`, etc.), and its OS hostname is updated accordingly. The farm event log will note: "System image clone of rig-01".
* Diskless machines boot from the same image on every startup: the same machine (with matching NICs) will reclaim its existing rig record instead of creating a duplicate entry on each boot.
* Images made with older Agent versions (`1.0.6` and earlier, which did not record NICs in config) are also recognized: when the master detects the same identity coming from a machine with different NICs, it registers it as a new rig without affecting the original rig. It is recommended to upgrade the master image's Agent to `1.0.7` before cloning.
* Cloning a **Master** machine: The clone will join the farm as a regular worker rig (wiping master-specific data: farm state, LAN certificates, miner package cache, and pool proxy binaries), leaving the farm's actual master unchanged. Clones of older master versions will be rejected by the server, automatically convert to worker rigs, and restart the Agent.
* If **all** NICs on a rig are replaced, it will be treated as a new rig (replacing just one NIC has no effect); simply delete the old rig record from the rig list. If all NICs on a master are replaced, reinstall the master using the farm token.

## 4. Start Mining

1. **Miners** (Admin): Add versions for the miners you want to use—upload a package, enter an official download URL, or click **GitHub** to pick an official release directly.
For custom-compiled XMRig builds (such as no-fee `xmrig-iniaku`), upload them as a version under **xmrig**; the archive must contain `xmrig` or `xmrig.exe`.
2. **Wallets**: Add your wallet addresses.
3. **Flight Sheets**: Create a flight sheet by selecting a coin, wallet, pool, and miner.
4. Select rigs in the rig list → **Flight Sheet** → choose the flight sheet you just created.

### Mining Simultaneously with Different CPU and GPU Miners

There are two ways to achieve the exact same result:

* **One CPU Flight Sheet + One GPU Flight Sheet**: A rig can run two flight sheets at the same time—one mining on the CPU and one on the GPU. Applying a flight sheet only replaces the existing one on the **same device**: applying a CPU flight sheet replaces only the CPU sheet while GPU mining continues uninterrupted (without restarting the GPU miner), and vice versa. A flight sheet that uses both CPU and GPU will replace both. Bulk actions include **Stop CPU Flight Sheet** and **Stop GPU Flight Sheet**, and each active flight sheet on the rig details page has a **Stop** button. Device assignment is determined by the miner (XMRig defaults to CPU; GPU-only miners default to GPU; custom miners and SRBMiner without explicit device settings follow the flight sheet's CPU / GPU category or coin).
* **Multiple Miners in One Flight Sheet** (**Add Another Miner**): They run **simultaneously** on the rig—for example, Miner 1 runs XMRig for XMR (CPU), while Miner 2 runs lolMiner / Rigel for a GPU coin.

Miners that support both CPU and GPU (XMRig, SRBMiner-MULTI, custom miners) provide a **Mining Device** option to separate them and prevent device conflicts:

* **Miner Default**: XMRig mines on CPU only; SRBMiner decides automatically.
* **CPU Only** / **GPU Only** / **CPU + GPU**: XMRig uses `--no-cpu --cuda` or `--cuda`; SRBMiner uses `--disable-gpu` or `--disable-cpu`. Mining on NVIDIA GPUs with XMRig requires the `xmrig-cuda` plugin (`libxmrig-cuda.so` / `xmrig-cuda.dll`) to be included in the package.
* Custom miners: Used to label hashrate as CPU or GPU; `%DEVICE%` can be used in the arguments template, and the `MINEHUB_DEVICE` environment variable (`cpu` / `gpu` / `both`) is available inside startup scripts.

The rig list and rig details page display each miner's hashrate by coin, labeled with CPU / GPU.

### Flight Sheet Categories

Filter by category at the top of the Flight Sheets page: **CPU** and **GPU** are built-in categories. Flight sheets without an assigned category are categorized automatically (those using GPUs go to GPU; the rest go to CPU). Use **Manage Categories** to create, rename, or delete custom categories (e.g., by location or purpose). You can assign a category when editing a flight sheet or move it directly using the category menu at the bottom of the flight sheet card. Deleting a category does not delete its flight sheets; they simply revert to auto-categorization.

When selecting flight sheets for rigs (via bulk actions or the rig details **Flight Sheet** tab), they are grouped by the same categories and remember your selected tab; the rig list can also filter rigs by their active flight sheet category.

### Compact View

Click **Compact** in the top-right corner of the rig list to toggle Compact View: it hides OS, IP, flight sheet, miner version, and separate CPU / GPU power breakdowns (showing total power only), while shares show only each miner's rejection rate. Each rig takes up less vertical height—fitting roughly 1.5x more rigs per screen on desktop and reducing each rig to 2–3 lines on mobile. Your browser remembers this setting.

### Shares and Rejection Rate

A dedicated **Reject Rate** column appears next to **Hashrate** in the rig list, broken down per miner:

* Normal view: One line per miner; when mining with both a CPU and GPU miner, they appear on two stacked lines, e.g.:
```
CPU  0.5%  A 200 R 1
GPU  0.9%  A 225 R 2

```


`A` stands for accepted shares, and `R` stands for rejected shares. When only one miner is active, the CPU / GPU label is omitted; when two miners share the same device type, the miner name is shown instead. Miner names and versions remain visible below the hashrate.
* Compact view: Shows rejection rates only, e.g., `CPU 0.5% · GPU 0.9%`.
* Highlighted in red if there are rejected shares, and green when at `0%`.
* On mobile (where column headers are hidden), the rejection rate appears below the hashrate (prefixed with "Reject Rate" in normal view).

The miner list under the rig details **Overview** tab also displays shares and rejection rates for each miner.

### "Display" Options

Click **Display** (to the left of the **Compact** button in the rig list) to configure:

* **Hide CPU**: Hides CPU temperature and usage mini-boxes for all rigs.
* **Hide Idle CPU**: Hides the CPU mini-box on rigs where no miner is actively mining on the CPU (remains visible if a miner's target device is unspecified).
* **Show Acceptance Rate**: Changes the **Reject Rate** column to **Accept Rate**, showing the percentage of accepted shares (`100%` in green when there are no rejections).
* **Show Driver Version**: Adds a **Driver** column between the rig name and CPU / GPU boxes displaying the NVIDIA driver and CUDA version, e.g., `595.112.07 (CUDA13.2)`; displays `—` for rigs without NVIDIA drivers.

These settings are saved in your current browser. To hide the CPU mini-box for a specific rig across all accounts, enable **Hide CPU Mini-Box** under that rig's **Settings** tab.

### Favorite Rigs

Click the star icon next to a rig's name to favorite it, and click again to unfavorite. In the status filter bar, **Favorites** (located between **Online** and **Issues**) displays only your favorited rigs. Favorites are saved per user account and sync across browsers and mobile devices.

### 24-Hour Sparklines per GPU

In the GPU table on the rig details page, sparklines appear next to **Hashrate** and **Fan**, plotting that GPU's hashrate and fan speed over the past 24 hours (sampled every 10 minutes) so you can spot fluctuations, drops, or fan anomalies at a glance. Hover over the chart (or tap on mobile) to see the 10-minute average and time window; gaps indicate when the rig was offline or the GPU reported an error. Sparkline data is recorded by the server every 10 minutes and retained for 48 hours (data accumulation begins after upgrading to `1.0.9`).

### Mining via Startup Scripts (Uploading an Entire Miner Folder)

Ideal for pre-configured miner folders such as `xmrig-iniaku`, where the folder already contains the miner binary, `config.json`, and a startup script that runs with a double-click.

1. Go to **Miners** → **Custom Miners** → **New**, and select **Startup Script** as the launch method. The default script is `start.bat` for Windows and `start.sh` for Linux (you can also specify a relative path inside the folder; `.cmd` and `.ps1` are also supported on Windows). For hashrate source, select **XMRig API Compatible** (for XMRig forks) or another miner type, or use log regex.
2. Click **Upload** on the custom miner, choose **Entire Folder**, and select your miner folder (the browser automatically zips it). Upload the Windows and Linux folders separately; the system auto-detects the version number and OS from the folder name and file types. You can also zip and upload the archive manually.
3. Select this miner in a flight sheet. Wallet and pool fields can be left blank (as they are defined in your config file), while the coin field is used for hashrate statistics.

During mining, the Agent executes the startup script inside the extracted folder, which in turn launches the miner and config file in the same directory:

* **Hashrate & Shares**: If XMRig's HTTP API is enabled in the config file (`"http": {"enabled": true, "port": ...}`), the Agent reads stats directly from the API; otherwise, it parses hashrate (`speed 10s/60s/15m` lines), shares (`accepted (N/M)`), and pool info from the miner logs. For other miners, specify the **API Port** (configured in your config file) or log regex rules in the custom miner settings.
* **Watchdog, Restart & Stop** work normally: stopping or restarting cleanly terminates both the script and the miner process it spawned, leaving no orphan or duplicate processes. Your script must run the miner in the foreground (do not background it with `start`, `&`, `nohup`, or `screen`); a trailing `pause` in `.bat` files is harmless.
* Folders zipped on Windows work seamlessly on Linux: CRLF line endings in scripts are automatically converted, executable permissions are granted to binaries and scripts, and scripts without a `#!` shebang are executed via `bash`.
* Optional argument templates are passed directly to the script (received via `%*` in `.bat` or `"$@"` in `.sh`), supporting variables like `%WAL% %POOL% %WORKER% %API_PORT%`. Scripts can also read environment variables: `MINEHUB_WORKER`, `MINEHUB_WALLET`, `MINEHUB_POOL`, `MINEHUB_PASS`, `MINEHUB_ALGO`, and `MINEHUB_API_PORT`.

### Overclocking Notes

* Enter a single value to apply it uniformly across all GPUs, or enter space-separated values to configure each GPU individually; leave fields blank to use driver defaults.
* **Memory offset values are 2x Windows Afterburner values** (matching HiveOS / Linux `nvidia-settings` and NVML conventions). An Afterburner `+500` offset equals `1000` here.
* Locking the core clock (e.g., `1200`) is generally more stable and power-efficient than applying a core offset.
* Overclocking on Linux requires the Agent to run as `root` (configured automatically by the install script); laptop GPUs and certain models do not permit OC changes and will display an error on the rig details page.
* For machines where you only want monitoring without allowing the Agent to modify any GPU parameters, set the environment variable `MINEHUB_OC_READONLY=1` on the Agent service.

### Overclocking Individual GPUs

In the GPU table under the rig details **Overview** tab, each card displays its model, VRAM capacity, and GPU brand on the first line, followed by VRAM brand/type (e.g., `Micron GDDR6X`), VBIOS version, and power limits (min, default, max) on the second line. The temperature column shows core temp on top and memory temp below; the right side displays current **Power Limit / Core / Memory / Fan** settings (a lock icon indicates locked clocks).

* Click the OC button on the far right of a GPU row to modify only that specific GPU: other GPUs remain untouched, blank fields revert to defaults, and **Reset to Default** clears that GPU's custom settings. Clicking **All** in the table header opens the rig's **Overclocking** tab to configure all GPUs at once.
* If the rig is currently using an OC template, saving individual GPU changes converts the rig to custom per-rig OC settings based on the template's values with only that GPU modified (subsequent edits to the template will no longer affect this rig unless you re-apply the template on the **Overclocking** tab).
* Clearing a GPU's fan value returns that GPU's fan control to automatic (managed by Auto-Fan if enabled).
* GPU brand is read from the PCI subsystem vendor ID; VRAM brand, type, and memory temperature are retrieved via NVIDIA's NvAPI (`nvapi64.dll` on Windows, `libnvidia-api.so.1` on Linux).
* **Memory Temperature**: Available only on GPUs equipped with VRAM temperature sensors—primarily desktop GDDR6X cards such as RTX 3080 / 3090 / 4070 / 4070 SUPER / 4070 Ti / 4080 / 4090 (generally absent on laptop GPUs). Windows reads this natively; on Linux, the driver does not expose it, so the Agent reads GPU registers directly, requiring `iomem=relaxed` in the kernel boot parameters (add to `GRUB_CMDLINE_LINUX` in `/etc/default/grub`, run `sudo update-grub`, and reboot). If missing, the Agent log will display a reminder. To disable VRAM temperature reading, set `MINEHUB_NO_VRAM_TEMP=1` on the Agent service.

### Renaming Rigs

When you rename a rig in its **Settings** tab, the Agent also updates the machine's OS hostname to match (retaining only English letters, numbers, and `-`, e.g., `Rig 01_a` → `Rig-01-a`; names containing only Chinese characters or only numbers will not change the OS hostname, as noted in the event log):

* Ubuntu: Takes effect immediately via `hostnamectl`, updates `/etc/hosts`, and prevents `cloud-init` from reverting the hostname on reboot.
* Windows: Takes effect after a reboot (the Agent will not reboot the machine automatically), noted in the farm event log.

To prevent the Agent from modifying the OS hostname on a specific machine, set the environment variable `MINEHUB_NO_HOSTNAME=1` on the Agent service.

### Deleting Rigs

When you delete a rig via **Settings** → **Danger Zone** (requires Agent `1.0.5` or newer):

1. The rig stops mining and restores default GPU clocks/parameters (if OC was applied).
2. All downloaded miners are deleted (`miners` and `tmp` inside the data directory, plus `cache` on a master).
3. The Agent reports "Miners deleted" to the server, which immediately removes the rig's record (logged in farm events).
4. The Agent automatically uninstalls itself: stops and removes the service, deletes the entire data directory (configs, logs, state) and program binaries; on Windows, it also removes the firewall rules and Defender exclusions added by the installer, while an Ubuntu master removes its `ufw` rules.

* Offline rigs appear as **Deleting** in the list and execute the removal automatically the next time they come online. If the machine will never come back online, click **Delete Record Only** on the rig page; click **Cancel Deletion** if you change your mind.
* Agents `1.0.4` and older do not self-uninstall: deleting removes the server record and stops mining, requiring manual uninstallation on the machine (see "Common Commands").
* When a new master is installed with the same farm token, the displaced old master becomes a worker rig; deleting it will notify it on its next server check-in (within 5 minutes) to self-uninstall.
* Manually executed Agents (`minehub-agent run --data <dir>`, not running as a service) only delete their data directory and binaries upon removal, without touching services, firewall rules, or Defender.

### Migrating Rigs to Another Farm

When you have two or more farms, a **Migrate Rigs** button appears in the top-right corner of the farm's rig list: select the source farm, check specific rigs or **All Rigs**, and confirm twice to start. Migrated rigs appear in the current farm and are removed from the source farm.

* **Mining must be stopped first**: The dialog lists any rigs currently mining and offers a one-click stop button. Migrated rigs arrive stopped; click **Start Mining** once migration completes.
* **When the target farm has a Master**: Rigs switch communication to the target farm's master. Each rig verifies connectivity to the new master (and validates the LAN key) before switching; rigs that cannot connect remain in the source farm with the failure reason displayed in the dialog. If a rig fails to reach the new master within 3 minutes after switching, it automatically reverts to the source farm. Both the rigs and the target farm's master must be online. A source farm's master can only be migrated together with all of its rigs: it migrates last and converts into a regular worker rig in the target farm (the Agent restarts once automatically).
* **When the target farm has no Master**: Migrating partial rigs would leave them offline, so you can only migrate **all rigs along with the master** from the source farm, making that master the new master of the target farm. This migration updates server records only without touching the rigs, completing instantaneously (even for offline rigs). Alternatively, install a master in the target farm first, then migrate individual rigs.
* Flight sheets and OC templates are matched to the target farm via sync relationships or identical names; any unmatched items will need to be reassigned. Duplicate rig names are automatically renamed (e.g., `rig-01` → `rig-02`).
* Rigs undergoing migration show `Migrating → Target Farm` in the source farm and can be canceled from the migration dialog; any rig still remaining in the source farm after 15 minutes automatically cancels migration.

### Syncing Configurations from Other Farms

When you have two or more farms, **Sync from Other Farm** appears in the farm's **Settings**: select a source farm and the items to sync (Wallets, Flight Sheets, Overclocking, Settings), then click **Start Sync** to copy them immediately. Any subsequent changes made in the source farm will sync automatically (or click **Sync Now** anytime).

* Synced items are marked **Synced** and read-only in the target farm and can only be edited in the source farm. Existing flight sheets, OC templates, or categories with matching names (or matching coin + address for wallets) are replaced by the synced versions, while your other local items are preserved.
* Synced flight sheets automatically bring along their referenced wallets and categories; pool proxy ports are not synced (assigned independently by each farm's master).
* Deleting an item in the source farm also deletes its synced copy in the target farm, unless a rig is still actively using it, in which case it converts into a local item.
* Clicking **Stop Sync** or unchecking an item category preserves the already-synced items and converts them into editable local items. The same happens if the source farm is deleted.
* Circular syncing is prevented (if Farm A syncs from Farm B, Farm B cannot sync from Farm A).
* When two or more farms exist, a banner at the top of the New Wallet, Flight Sheet, and OC Template dialogs reminds you that you can sync from another farm, with a **Configure** link jumping straight to this setting (hidden once that category is already synced).

### Deleting the Master

Go to Farm **Settings** → **Danger Zone** → **Delete Master** (or inside the master's own rig **Settings** tab) and confirm twice:

1. The master stops mining and shuts down all pool proxies (TCP/TLS relays and `xmrig-proxy`).
2. It deletes all downloaded miners, the miner package cache (used by LAN rigs), and proxy binaries.
3. It uninstalls the Agent just like a worker rig (service, data directory, binaries, firewall rules, Defender exclusions), and the server subsequently deletes its record.

Other rigs on the LAN remain intact and continue mining with their last configuration; however, rigs using flight sheets with **Proxy via Master** enabled will be unable to reach their pools until a new master is installed. Afterward, run the Step 1 command (with the farm token) from Farm **Settings** on any machine to install a new master—LAN rigs will auto-discover and connect to it. If the master is offline when deleted, it likewise shows **Deleting** and allows **Cancel Deletion** or **Delete Record Only**.

### Temperature Colors, Power Consumption & Electricity Cost

* Mini-boxes in the rig list: CPUs appear first (one per physical socket, so dual-CPU systems show two boxes; temperature on top, utilization below), followed by GPUs (temperature on top, fan speed below). Default color thresholds: green at `72 °C` and below, orange for `73–82 °C`, red for `83–91 °C`, and dark red at `92 °C` and above; customize the three threshold cutoffs under Farm **Settings** → **Temperature Colors**.
* When a rig mines with both CPU and GPU simultaneously, hashrates are displayed separately with `CPU` / `GPU` labels (when XMRig runs CPU and CUDA together, they are distinguished via its `/2/backends` endpoint).
* Power consumption is broken down into CPU, GPU, and Total across the rig, farm, and All Farms views, with three separate lines on the power chart. GPU power comes from NVML, while CPU power comes from Linux RAPL or Windows OpenHardwareMonitor (requires running as Administrator / Service), defaulting to `0` if unreadable.
* Daily Electricity Cost = Total online rig power × Wall power multiplier (default `1.25` to account for PSU efficiency, motherboard, fans, etc.) × 24 hours × Electricity rate. Configure the rate (per kWh), currency, and multiplier in Farm **Settings**; hidden when the rate is set to `0`.

### Data Sync Interval & Refresh

By default, the master batches and sends statistics for the entire farm to the server every 10 seconds. To conserve bandwidth, increase **Stats Sync Interval** (`10–3600` seconds) in Farm **Settings**, which takes effect immediately upon saving. Communication between rigs and the master over the LAN remains at 10-second intervals, so offline detection is unaffected.

Clicking the refresh button in the top-right corner of the rig list or rig details page prompts the master to immediately push the latest data for all rigs without waiting for the next sync cycle.

### Master Pool Proxy Logs and Console

When **Proxy via Master** is enabled on a flight sheet, open the master's rig details page → **Logs** → **Proxy Logs** to inspect logs per port: either `xmrig-proxy` console output or connection logs for generic TCP/TLS relays (recording each worker connection's establishment, disconnection, duration, and traffic).

`xmrig-proxy` runs inside a pseudo-terminal on the master. After selecting an `xmrig-proxy` port, click **Open Console** to launch an interactive terminal supporting the same hotkeys as running `xmrig-proxy` in the foreground: `h` for hashrate, `c` for connections, `w` for worker list, and `v` for verbose mode. To prevent accidental termination of the proxy, `Ctrl+C`, `Ctrl+Z`, and `Ctrl+\` are blocked in the console; closing the console window leaves the proxy running undisturbed.

## Logs

* Server, master, and rig logs are rotated daily and by size (`10 MB` per file), automatically retaining the last **30 days**. If a machine's total log directory exceeds **1 GiB**, the oldest logs are deleted first. Agents check this hourly, and log disk usage is displayed under **Rig Info** on the rig details page.
* **Server Settings** → **Logs**: View server logs; **Clean Logs Now** immediately purges logs older than 30 days across the server, all masters, and all online rigs, as well as events, login logs, operation audit logs, and command history older than 30 days in the server database. Offline rigs are skipped during manual cleanup and will continue their regular hourly cleanup.
* You can also select specific rigs in the rig list and click **More** → **Clean Logs** to purge logs on those rigs only.
* Default server database retention periods: events for 90 days, login logs for 180 days, operation audit logs for 365 days, and command history for 30 days; statistical charts retain 1-minute granularity for 48 hours, 10-minute granularity for 31 days, and 1-hour granularity for 1 year.
