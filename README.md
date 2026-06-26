# Android Settings Toggle Automation via ADB / Frida / Root

A reference guide for programmatically toggling settings inside an Android app (e.g. Settings → App Update → Auto Update), covering ADB, Frida hooks, and root-based approaches — with multi-device scripting patterns.

---

## Approaches Overview

| Approach | Root needed? | App modification? | Reliability |
|---|---|---|---|
| ADB UI automation | No | No | High (fragile to UI changes) |
| ADB ContentProvider | No | No | Medium (depends on exposure) |
| Frida hook | Debuggable or root | No | High |
| Direct prefs edit | Yes | No | High |
| Repackage APK | No | Yes | High |

---

## 1. ADB (no root)

If the toggle maps to a `SharedPreferences` value or `ContentProvider`:

```bash
# Read prefs (requires run-as or world-readable location)
adb shell run-as com.example.app cat /data/data/com.example.app/shared_prefs/settings.xml

# Query/update via ContentProvider (if exposed)
adb shell content query --uri content://com.example.app.provider/settings
adb shell content update --uri content://com.example.app.provider/settings \
  --bind key:s:auto_update --bind value:s:true
```

---

## 2. ADB UI Automation (no root, most portable)

```bash
# Dump UI hierarchy to find resource IDs
adb shell uiautomator dump /sdcard/ui.xml
adb pull /sdcard/ui.xml

# Tap by coordinates
adb shell input tap <x> <y>

# Jump straight to the target screen
adb shell am start -n com.example.app/.SettingsActivity
```

---

## 3. Frida Hook (debuggable app or rooted device)

Find class/method names by decompiling the APK with **jadx** first.

```javascript
// frida -U -n com.example.app -l hook.js
Java.perform(() => {
  // Option A: intercept SharedPreferences writes
  const Editor = Java.use("android.app.SharedPreferencesImpl$EditorImpl");
  Editor.putBoolean.overload("java.lang.String", "boolean").implementation = function(key, value) {
    if (key === "auto_update") {
      console.log(`[*] Intercepted putBoolean(${key}, ${value}) → forcing true`);
      return this.putBoolean(key, true);
    }
    return this.putBoolean(key, value);
  };

  // Option B: hook the ViewModel setter directly
  const SettingsViewModel = Java.use("com.example.app.settings.SettingsViewModel");
  SettingsViewModel.setAutoUpdate.implementation = function(enabled) {
    console.log("[*] setAutoUpdate called, forcing true");
    return this.setAutoUpdate(true);
  };
});
```

---

## 4. Direct SharedPreferences Edit (root required)

```bash
adb shell
su
sed -i 's/name="auto_update" value="false"/name="auto_update" value="true"/' \
  /data/data/com.example.app/shared_prefs/settings.xml
am force-stop com.example.app
```

> **Note:** If the app uses Jetpack `EncryptedSharedPreferences`, the XML will be unreadable — use Frida instead.

---

## Multi-Device Scripting

### Without root — uiautomator2 (Python)

#### Install

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install uiautomator2 pytest pytest-xdist

# Push the uiautomator2 agent APK to all connected devices (once per device)
python -m uiautomator2 init
```

#### Basic script

```python
import uiautomator2 as u2
import subprocess

def get_connected_devices():
    result = subprocess.run(["adb", "devices"], capture_output=True, text=True)
    lines = result.stdout.strip().split("\n")[1:]
    return [l.split("\t")[0] for l in lines if "\tdevice" in l]

def toggle_auto_update(serial: str):
    d = u2.connect(serial)
    d.app_start("com.example.app")
    d(text="Settings").click()
    d(text="App Update").click()

    # Idempotency check — only click if not already enabled
    toggle = d(text="Auto Update").sibling(className="android.widget.Switch")
    d(text="Auto Update").wait(timeout=5)
    if not toggle.info["checked"]:
        toggle.click()
    else:
        print(f"[{serial}] Already enabled, skipping")

devices = get_connected_devices()
for serial in devices:
    toggle_auto_update(serial)
```

#### Parallel execution

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def safe_toggle(serial):
    try:
        toggle_auto_update(serial)
        return serial, "ok"
    except Exception as e:
        d = u2.connect(serial)
        d.screenshot(f"/tmp/fail_{serial}.png")
        return serial, f"error: {e}"

with ThreadPoolExecutor(max_workers=8) as ex:
    futures = {ex.submit(safe_toggle, s): s for s in get_connected_devices()}
    for f in as_completed(futures):
        serial, status = f.result()
        print(f"{serial}: {status}")
```

#### With pytest for per-device reporting

```python
# conftest.py
def pytest_generate_tests(metafunc):
    if "device" in metafunc.fixturenames:
        metafunc.parametrize("device", get_connected_devices())

# test_toggle.py
def test_auto_update_enabled(device):
    toggle_auto_update(device)
```

```bash
pytest -n auto  # parallel via pytest-xdist
```

---

### With root — direct prefs edit (faster, more reliable)

#### Bash

```bash
#!/bin/bash

PACKAGE="com.example.app"
PREF_FILE="/data/data/$PACKAGE/shared_prefs/settings.xml"
KEY="auto_update"

for serial in $(adb devices | awk '/\tdevice/{print $1}'); do
    (
        echo "[$serial] Processing..."
        adb -s "$serial" shell su -c "
            sed -i 's/name=\"$KEY\" value=\"false\"/name=\"$KEY\" value=\"true\"/' $PREF_FILE
            am force-stop $PACKAGE
        "
        echo "[$serial] Done"
    ) &
done
wait
echo "All devices complete"
```

#### Python (with error handling)

```python
import subprocess, concurrent.futures

PACKAGE = "com.example.app"
PREF_FILE = f"/data/data/{PACKAGE}/shared_prefs/settings.xml"

def set_pref(serial):
    cmd = [
        "adb", "-s", serial, "shell", "su", "-c",
        f"sed -i 's/name=\"auto_update\" value=\"false\"/name=\"auto_update\" value=\"true\"/' {PREF_FILE} "
        f"&& am force-stop {PACKAGE}"
    ]
    result = subprocess.run(cmd, capture_output=True, text=True)
    if result.returncode != 0:
        raise RuntimeError(result.stderr)
    return serial, "ok"

def get_devices():
    out = subprocess.check_output(["adb", "devices"], text=True)
    return [l.split()[0] for l in out.splitlines()[1:] if "\tdevice" in l]

with concurrent.futures.ThreadPoolExecutor() as ex:
    futures = {ex.submit(set_pref, s): s for s in get_devices()}
    for f in concurrent.futures.as_completed(futures):
        serial, status = f.result()
        print(f"{serial}: {status}")
```

### Rooted vs non-rooted comparison

| | uiautomator2 | root + sed |
|---|---|---|
| Speed per device | ~5–10s (UI nav) | <1s |
| Breaks on UI changes | Yes | No |
| Dependencies | Python + APK agent | Just adb |
| Handles screen-off/locked | No | Yes |
| Parallel safe | Needs care | Yes |
