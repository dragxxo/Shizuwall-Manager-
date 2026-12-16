# Shizuwall-Manager

A Termux Bash script that automatically toggles the [ShizuWall](https://github.com/AhmetCanArslan/ShizuWall) firewall based on **how you unlock your phone**. It uses [Shizuku](https://shizuku.rikka.app/) + RISH to watch `logcat` and react to screen and unlock events, with no persistent ADB connection needed.

## How it works

| Event | ShizuWall | Profile |
|-------|-----------|---------|
| Screen turns off | **OFF** | Switches to `Lockdown` |
| Unlock with **Password / PIN** | **ON** | n/a |
| Unlock with **Face** | **ON** | n/a |
| Unlock with **Fingerprint** | stays **OFF** | n/a |

The script tails `logcat` through RISH and watches these tags:

- `PowerGroup` / `PowerManagerService` – screen off / going to sleep
- `BiometricStatusRepositoryImpl` – fingerprint and face authentication success
- `KeyguardViewMediator` – `keyguardGone`, used to detect PIN/password unlocks

If the keyguard goes away with no preceding fingerprint success, it is treated as a PIN/password unlock and the firewall is turned on. Fingerprint unlocks are tracked with a flag so the firewall stays off.

## Requirements

- Android device with [Termux](https://termux.dev/)
- [Shizuku](https://shizuku.rikka.app/) installed and **running**
- RISH set up in Termux (`~/rish`, executable) – export it from Shizuku's "Use Shizuku in terminal apps" option
- [ShizuWall](https://github.com/AhmetCanArslan/ShizuWall) (`com.arslan.shizuwall`) installed and authorized
- A ShizuWall profile named **Lockdown**

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/dragxxo/Shizuwall-Manager-.git
cd Shizuwall-Manager-

# 2. Make sure RISH is in place and executable
chmod +x ~/rish

# 3. Make the script executable
chmod +x shizuwall_manager.sh
```

> Scripts are kept in the `versions/` folder. Use the latest one.

## Usage

Start Shizuku first, then run:

```bash
./shizuwall_manager.sh
```

Keep it running in the background, for example inside a `tmux` session or with `termux-wake-lock`:

```bash
termux-wake-lock
tmux new -s shizuwall './shizuwall_manager.sh'
```

Events are printed to the terminal and appended to `~/shizuwall_manager.log`.

### Example log

```
[2026-12-16 05:43:01] SCREEN OFF -> ShizuWall OFF + Lockdown profile
[2026-12-16 05:43:20] FINGERPRINT unlock detected -> ShizuWall remains OFF
[2026-12-16 05:43:20] keyguardGone after FINGERPRINT -> ShizuWall stays OFF
[2026-12-16 05:50:12] keyguardGone -> Password/PIN unlock -> ShizuWall ON
```

## Under the hood

The script sends broadcasts through RISH:

```bash
# Firewall on/off
am broadcast -a shizuwall.CONTROL \
  -n com.arslan.shizuwall/.receivers.FirewallControlReceiver \
  --ez state true|false

# Switch profile
am broadcast -a shizuwall.PROFILE \
  -n com.arslan.shizuwall/.receivers.ProfileControlReceiver \
  --es profile "Lockdown"
```

## Troubleshooting

- **`RISH not found or not executable`** – check that `~/rish` exists and run `chmod +x ~/rish`.
- **`Cannot communicate with Shizuku through RISH`** – Shizuku isn't running. Start it (wireless debugging or root) and try again.
- **Nothing triggers** – log tags and message formats can differ between Android versions and OEM skins. Run `logcat -s KeyguardViewMediator:D BiometricStatusRepositoryImpl:D` and compare against the strings in the script.
- **Script stops after a while** – Android may be killing Termux. Disable battery optimization for Termux and use `termux-wake-lock`.

## License

[MIT](LICENSE) © 2026 dragxxo
