# Cockpit+ Open-Source Full-Screen Navigation Suite: GitHub Cloud Build and MGU Store Installation Guide

> Local source directory: `C:\Users\ASUS\.gemini\antigravity\scratch\idrive7-cockpit-plus`<br>
> The repository retains a streamlined source tree and patches (98 files total, below GitHub's 100-file web upload limit; Git is not required).

---

## 1. Open-Source Full-Screen Navigation Components

There is no need to buy or rely on paid, closed-source full-screen map packages from third-party vendors. After you start a release from **`Actions`** on GitHub, the cloud build compiles and publishes the complete MGU component set from upstream open-source code in an Ubuntu 18.04 Docker environment:

1. **`cluster-render` (`0.8.14`)**: Based on `robertnisipeanu/idrive-apps` (MPL-2.0/GPL-3.0), with a `1632x720` full-screen texture limit patch; provides layered composition for cluster `0x203` + `0x100` and HUD `0x323`.
2. **`waze-on-cluster` (`0.14.16`)**: Based on `robertnisipeanu/idrive-apps` (GPL-3.0); enables **`1632x720` FullView resolution, GPU scaling (`hosted_vpp_scale = 1`) and `--res 1632x720`** by default (CarPlay AMAP / Baidu / Apple Maps / Google Maps / Android Auto). It contains **no redundant C++ windows that cover Cockpit+**.
3. **`robertn_waze_cluster` (`0.6.16`)**: The *Maps on Cluster* control panel in the car, for one-touch activation/status of CarPlay / Android Auto memory patches, HUD map toggling, and log viewing.
4. **`mgu-render` (`0.6.26`, optional)**: From `robertnisipeanu/mgu-store` (`idrive7-renderd` / `mgu-renderd` upstream); shared by other 60 fps OpenGL ES 2 cluster apps.
5. **`cockpit-fullview` (`1.0.0`)**: Supports vehicles retaining the older paid `waze-on-cluster 2.x` by automatically switching to an `ID7-cockpit` configuration without C++ windows. Vehicles with the open-source `0.14.16` above skip this component automatically.
6. **`id7_cockpit_plus` (`0.9.4`, Cockpit+ app)**: Uses the native **`host` protocol** in `cluster-render` to render the full-screen CarPlay map beneath panel `0x203` (`144,0`, `1632x720`). With a **GLSL curved fade mask**, it renders the 5AU lane bar, centered 350 m iOS turn card, ETA pill, digital speed, vehicle status cards and HUD above the map. All iDrive menus, settings and diagnostic pages are localized through BMW `StringBundle`.

---

## 2. Removal and Recovery Checks (Important)

1. **Safe to remove:**
   - The old `chyiz` cluster app (`idrive7-cluster-plus`).
   - Older vendor-modified full-screen maps (`waze-on-cluster 2.x`), `cluster-render 2.x`, `idrive7-renderd 2.x`, and other HUD overlay plugins.
2. **⚠️ Never remove these two base components:**
   - **`mgu-store` (the store app)** and **`mgu-deploy` (the installer)**. Removing them makes MGU Store disappear from the head unit; restoring it requires reconnecting a computer over USB/SSH.
3. If an older third-party tool changed `/var/opt/cluster-render/cluster-render.local.conf` to `panel_slot = 0x202`, use SSH to run `sh scripts/configure-cluster-slot.sh --revert` once and restore `0x203`.

---

## 3. Uploading Repository Updates Through GitHub's Website (98 Files)

1. Confirm the local `C:\Users\ASUS\.gemini\antigravity\scratch\idrive7-cockpit-plus` folder contains no leftover `dist/` or `oap-sdk/` directories.
2. In Windows File Explorer, enable **`Show hidden items`** so `.github` is visible.
3. Open [`Hyperionism/idrive7-cockpit-plus`](https://github.com/Hyperionism/idrive7-cockpit-plus) and choose **`Add file` -> `Upload files`**.
4. Select all items in the local `idrive7-cockpit-plus` folder and drag them into the upload area:
   - Folders: `.github`, `apps`, `bench`, `docs`, `native`, `release`, `scripts`, `shared`, `test`, `tools`, `vendor`.
   - Files: `.gitignore`, `LICENSE`, `README.md`, `mgu-repo.json`, `package.json`.
   - *(If the browser skips `.github` contents, open `.github/workflows/` separately and drag in `release.yml` and `ci.yml` to replace them.)*
5. Click the green **`Commit changes`** button at the bottom.

---

## 4. Start the GitHub Cloud Docker Build and Publish

1. Open **`Actions`** at the top of the repository. Select **`Build and Publish MGU Store Release`** on the left, then **`Run workflow`** on the right. Leave `tag` blank to read `v0.9.4` automatically.
2. The cloud Docker build compiles all native C/C++ components and runs the C++ unit tests. It takes about **3–5 minutes**.
3. When the run turns green (`✅`), open **`Releases` -> `v0.9.4`** on the right. You should see all six component `.tgz` files, `catalog.json`, and `mgu-store.json`.

---

## 5. Install the Components Through MGU Store

1. Connect the head unit to a hotspot, then open **MGU Store -> Sources -> Add Releases source** and enter `Hyperionism/idrive7-cockpit-plus`.
2. Install **`Cockpit+` (`id7_cockpit_plus`)**. MGU Store automatically downloads and installs `cluster-render`, `waze-on-cluster`, `cockpit-fullview`, and Cockpit+ in order.
3. We also recommend installing **`Maps on cluster` (`robertn_waze_cluster`)** from the same source to check/activate CarPlay and Android Auto memory patches and switch HUD maps. Install **`mgu-render`** too if you need other 60 fps cluster apps.
4. After installation, hold the volume knob for about 30 seconds to reboot the head unit.
5. To switch map modes (`1632x720 Full-screen` / `1088x480 Centered` / `Off`) or adjust the cluster bezel fade mask, open **`Cockpit+ -> Cluster -> Nav & Speed Positions / Trigger...`** in iDrive.
