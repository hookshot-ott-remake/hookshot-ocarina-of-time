# hookshot-ocarina-of-time

Static recompilation pipeline (`git.notrexed.dev/Hookshot/Hookshot`) compiling user-owned Switch 2 *Ocarina of Time* (`0400486024DEC000`, `v131072`) copies directly into native Vulkan executables.
<img width="320" height="277" alt="images1" src="https://github.com/user-attachments/assets/351ed485-fdbe-4320-a2c8-3d3d459bf03d" />
<img width="1600" height="985" alt="images2" src="https://github.com/user-attachments/assets/3fc29471-9133-4f34-9828-614ace94d98d" />

## Build Checklist (`v2.3.2`)

- [x] **External Save Backups & `--user` Mode**: Keeps the newest 20 save snapshots outside the binary folder so updates never reset configs.
- [x] **Intel XeSS, DLSS & CRT Filters**: Ships XeSS + Native AA, DLSS, Linux FSR 4 toggle, auto VRAM budgeting, and CRT TV/monitor shaders under the `Insert` menu.
- [x] **Vulkan-Only Builds & GPU Fixes**: Faster link times, Intel Arc B580 parallel shader compilation, and NVIDIA water device-lost crash fixes.

Inspect local `.nup` headers via `src/nup_probe.rs`. No Nintendo assets or keys are distributed.
<img width="500" height="280" alt="images3" src="https://github.com/user-attachments/assets/6678ead6-99b6-44e7-b09d-9f379c1b2f26" />
<img width="576" height="324" alt="images4" src="https://github.com/user-attachments/assets/4355c761-3fb0-4bff-a2f4-90c8d234a9ea" />

<details>
<summary>Recomp & CRT Captures (6)</summary>

<img width="576" height="324" alt="images5" src="https://github.com/user-attachments/assets/c58d2dd4-c1a8-42e3-8940-57eea7e666f4" />
<img width="640" height="480" alt="images6" src="https://github.com/user-attachments/assets/60f965b8-2e96-45fe-861f-c64144044341" />

</details>
