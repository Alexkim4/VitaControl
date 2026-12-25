# VitaControl (8BitDo Pro 3 Mod)

Use Bluetooth controllers on your PlayStation Vita!

> Forked from [Hydr8gon/VitaControl](https://github.com/Hydr8gon/VitaControl) with added support for the **8BitDo Pro 3** in D-input mode and multi-controller stability fixes.

## What's Added in This Fork

* **8BitDo Pro 3 Support (D-input Mode)**
  * Parses Bluetooth HID input reports (`Report ID 0x04`) for **8BitDo Pro 3** (`VID 0x2DC8`, `PID 0x6009`) in **D-mode**, including analog stick deadzone filtering.
  * Face buttons are mapped by **physical position** (`B` → `✕`, `A` → `○`, `Y` → `□`, `X` → `△`).
  * Other 8BitDo controllers (`VID 0x2DC8`) sharing the same D-mode report `0x04` layout may also work.
* **Multi-Controller Buffer Fix**
  * Uses dedicated HID input buffers and `SceBtHidRequest` slots per controller port (up to 4 controllers), preventing simultaneous controllers (e.g. DualShock 4 + 8BitDo Pro 3) from overwriting each other's inputs.
* **Diagnostic Logging**
  * Logs Bluetooth connection events (`VID`, `PID`, assigned driver) to `ur0:data/vitacontrol_log.txt` (capped at 400 lines per boot) to assist with troubleshooting.

## Supported Controllers

* **8BitDo Pro 3 Controller (D-input mode)** *(added in this fork)*
* Sony DualShock 3 Controller
* Sony DualShock 4 Controller
* Sony DualSense Controller
* Sony DualSense Edge Controller
* Microsoft Xbox One Controller
* Nintendo Switch Pro Controller

## Downloads

Automated builds (`vitacontrol.skprx`) are generated via GitHub Actions on every push:
* Download the **`vitacontrol`** artifact from the latest successful run on the [GitHub Actions page](https://github.com/Alexkim4/VitaControl/actions) (or check [Releases](https://github.com/Alexkim4/VitaControl/releases) if available).

## Usage

1. Copy `vitacontrol.skprx` to `ur0:tai/` on your PS Vita.
2. Add `ur0:tai/vitacontrol.skprx` under the `*KERNEL` section in `ur0:tai/config.txt`:
   ```ini
   *KERNEL
   ur0:tai/vitacontrol.skprx
   ```
3. Reboot your PS Vita.
4. *(For 8BitDo Pro 3)* Set the mode switch on the controller to **`D`** (D-input), enter pairing mode, and pair it via **Settings → Devices → Bluetooth Devices**.
   * If a controller doesn't respond right after initial pairing, reboot the Vita once more.

### 8BitDo Pro 3 Button Mapping

| 8BitDo Pro 3 (D-mode) | PS Vita |
| :--- | :--- |
| `B` (South) | Cross (`✕`) |
| `A` (East) | Circle (`○`) |
| `Y` (West) | Square (`□`) |
| `X` (North) | Triangle (`△`) |
| D-Pad / Left & Right Sticks | D-Pad / Left & Right Sticks |
| `L1` / `R1` | `L1` / `R1` |
| `L2` / `R2` | `L2` / `R2` (`L` / `R` Trigger) |
| `L3` / `R3` | `L3` / `R3` |
| `Select` (`-`) / `Start` (`+`) | `Select` / `Start` |
| `Home` | `PS` Button |

## Building

### With VitaSDK Installed Locally
Install [VitaSDK](https://vitasdk.org), then run:
```bash
mkdir -p build && cd build && cmake .. && make -j$(nproc)
```

### With Docker
```bash
docker run --rm -v "$PWD:/work" -w /work vitasdk/vitasdk:latest \
  bash -c "cmake -B build -S . && cmake --build build -j\$(nproc)"
```

## Credits

* [Hydr8gon/VitaControl](https://github.com/Hydr8gon/VitaControl) — Original VitaControl project by Hydr8gon
* [MERLev/ds34vita](https://github.com/MERLev/ds34vita) — Base plugin by MERLev
* [xerpi/ds3vita](https://github.com/xerpi/ds3vita) & [xerpi/ds4vita](https://github.com/xerpi/ds4vita) — Original DualShock 3/4 Vita plugins by xerpi
