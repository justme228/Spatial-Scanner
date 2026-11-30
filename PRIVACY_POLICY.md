# Privacy Policy — Spatial Scanner
**Effective Date:** November 28, 2026  
**Publisher / Developer:** Passthrough Studio (`Maksym Denysenko`)
## Summary
**Spatial Scanner** runs 100% locally on your Meta Quest headset. We do not collect personal information, run ads or analytics, or record your camera feed. Data only leaves your headset if you manually submit an optional in-app bug report.
## 1. Permissions & On-Device Processing
To provide real-time Mixed Reality object detection, Spatial Scanner uses the following permissions strictly on-device:
- **Passthrough Camera Access (`horizonos.permission.HEADSET_CAMERA` & `android.permission.CAMERA`):** Processes live passthrough frames in volatile memory with an on-device AI model to detect real-world objects. Frames are never recorded, saved, or uploaded unless you manually opt in to attach a single snapshot in the Report a Bug form.
- **Spatial / Scene Data (`com.oculus.permission.USE_SCENE`):** Measures 3D depth locally via Meta's Environment Raycast API to anchor bounding boxes and contours to physical objects. Spatial data is never stored externally or transmitted off-device.
## 2. Local Storage
Discovered objects, unlocked achievements, equipped effects, box color preferences, and safety notice acceptance are saved locally on your headset via Unity `PlayerPrefs`. This data is never uploaded to any server.
## 3. Optional In-App Bug Reports
Only if you open **Settings → Report Bug** and actively press **Send Report** does the app send over HTTPS:
- Your selected bug category and typed message.
- Basic non-identifying technical diagnostics (app version, headset model, visualization mode, power profile, approximate FPS).
- **Opt-in View Screenshot:** A single view snapshot is attached **only** if you manually check **Attach View Screenshot** (unchecked by default).
Bug reports are routed through a private Cloudflare Worker directly to the developer's private issue channel solely for fixing bugs and are deleted once resolved.
## 4. Data Sharing
We do not sell, rent, or share user data with third parties, advertisers, or data brokers.
## 5. Deleting Your Data & Revoking Permissions
- **In-App Reset:** Open the floating menu → **Settings** → **Delete User Data** → **Yes, Erase**. This immediately erases all local progress and preferences, revokes headset permissions on HorizonOS, and restarts the app in a fresh state.
- **System Settings:** You can also manage or revoke permissions anytime via **Settings → Quest Permissions** or Meta Horizon OS App Settings.
- **Bug Report Deletion:** To request deletion of a previously submitted bug report, email maksymdenysenkoo@gmail.com with the approximate date/time and category of your report, and we will delete it within 7 business days.
## 6. Children's Privacy
Spatial Scanner does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your region).
## 7. Contact
For privacy questions or support, please send me an email: maksymdenysenkoo@gmail.com
