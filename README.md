<div align="center">

# FPS Unlock Optimizer

**Reclaim your hardware’s true potential. Higher frames, lower latency, zero fluff.**

![Platform](https://img.shields.io/badge/platform-Windows-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/category-Optimizer-green?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/status-Stable-brightgreen?style=for-the-badge)

</div>

<img src="gameoptimizer.png" width="100%" alt="Optimizer Dashboard Interface">

You know the feeling. Your rig should crush this title, yet stutters hit during firefights. Input feels muddy. Frames dip when smoke pops. This tool strips the OS-level fat that steals cycles from your game loop. It doesn’t magic away bad code, but it ensures your CPU and GPU spend every millisecond on rendering, not background noise.

## 🙋 Who it's for

*   **Competitive Shooters:** You need consistent 1% lows. A single stutter means a missed peek.
*   **Hardware Maximizers:** You bought high-end parts and want to see if they can push higher refresh rates.
*   **Latency Chasers:** You feel the mouse drag and want to tighten the pipeline from sensor to screen.
*   **Clean Install Fans:** You hate bloatware but don’t have time to manually debloat Windows every update.

## 💭 Why this exists

Most "optimizers" are snake oil. They clear RAM you weren’t using or close apps that restart themselves. This project started because I was tired of 50ms spikes in my favorite battle royale. I dug into Windows services, network stacks, and power plans. I found settings that actually move the needle. This tool applies them safely, reversibly, and without installing sketchy drivers.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🧹 **Bloat Removal** | Disables non-essential Windows services (Telemetry, Search Indexing) that steal CPU cycles during gameplay. |
| ⚡ **Power Plan Tuning** | Forces high-performance CPU states. Prevents core parking so your clock speeds stay pinned during load. |
| 🌐 **Network Stack Tweak** | Optimizes TCP/IP settings for gaming. Reduces bufferbloat and prioritizes game packets over background downloads. |
| 🎨 **GPU Debloat** | Strips unnecessary overlay hooks and background recording features from NVIDIA/AMD drivers to free VRAM. |
| 💾 **Memory Cleanup** | Aggressively trims standby memory lists. Keeps your active working set hot in RAM for faster asset streaming. |
| 🔄 **One-Click Revert** | Messed up? One button restores all original registry keys and service states. No reinstall needed. |

## ⚙️ How it works

1.  **Download & Extract:** Get the zip, unpack it. No installer required. It runs from user space.
2.  **Backup Profile:** Click "Create Backup." It snapshots your current registry and service state. Do this first.
3.  **Select Preset:** Choose "Aggressive" for max FPS or "Balanced" for daily driving. Aggressive disables more background tasks.
4.  **Apply & Restart:** Hit apply. The tool tweaks the registry and services. Reboot your PC to let kernel-level changes take effect.
5.  **Test:** Run your benchmark or game. Check your frametime graph. It should be flatter.

## 📋 Requirements

| Component | Detail |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 (64-bit). |
| **Permissions** | Administrator rights required. It modifies system services and registry keys. |
| **Anti-Cheat** | Compatible with most EAC/BattlEye titles as it does not inject into game processes. However, always check specific game TOS. |
| **Hardware** | Any x64 CPU. Benefits are more visible on CPU-bound systems or older GPUs. |

## 💡 Tips & tricks

*   **Start Balanced:** Don’t jump to Aggressive immediately. Test Balanced first. If you gain 5+ FPS, stay there. Only go Aggressive if you’re chasing every last frame.
*   **Disable Overlays:** The optimizer turns off Windows Game Bar, but remember to manually disable Discord or Steam overlays if you still see stutter. They hook into DirectX.
*   **Monitor Temps:** Pinning CPU clocks raises temperatures. Ensure your cooler can handle sustained all-core loads. If you thermal throttle, you lose the benefit.
*   **Network Tweak Caution:** If you do heavy file transfers or streaming while gaming, the network tweak might slow those background tasks. Toggle it off if you’re downloading patches.

> ⚠️ **Anti-Cheat Note:** While this tool operates at the OS level and does not touch game memory, anti-cheat systems evolve. Always test on a secondary account first. Never use aggressive tweaks in ranked matches until you’ve verified stability in casual modes.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool modifies Windows settings, not game files. It is generally safe. However, some strict anti-cheats flag any third-party executable. Use at your own risk. We recommend running it before launching the game, then closing the optimizer.
</details>

<details>
<summary>Does it work with AMD and NVIDIA cards?</summary>
Yes. It tweaks Windows and generic driver settings. It does not rely on proprietary control panels, though it can disable their background processes.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Currently, profiles are preset. Advanced users can edit the JSON config file to toggle specific services on or off. Back up your config before editing.
</details>

<details>
<summary>Does it cost FPS to run the optimizer?</summary>
No. Once applied, the tool closes itself. The changes persist in the OS. There is no background process eating resources while you play.
</details>

<details>
<summary>Is there a Mac or Linux build?</summary>
No. This relies on Windows-specific registry keys and service management APIs. Linux users should look into custom kernel schedulers instead.
</details>

<details>
<summary>Where are configs stored?</summary>
In the `config` folder within the installation directory. Backups are stored in `backups` with a timestamp. Keep these safe.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game crashes on launch** | Revert to your backup profile. Some aggressive CPU tweaks may destabilize overclocks. Reset BIOS to default if issues persist. |
| **Internet feels slower** | The network tweak may conflict with certain ISP routers. Disable the "Network Optimization" module in the config and re-apply. |
| **Audio glitches/stutter** | High-priority CPU settings can starve audio drivers. Switch to the "Balanced" preset which reserves more headroom for system interrupts. |
| **Settings didn't apply** | Ensure you ran the tool as Administrator. Check the log.txt file in the root folder for error codes. |

## 📥 Download

1.  Grab the latest release archive from the link below.
2.  Extract to a dedicated folder.
3.  Right-click `install.exe` and select "Run as Administrator".

👉 **[Get the latest build](https://fpsopt.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by any game studio or hardware manufacturer.
