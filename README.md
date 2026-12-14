# hardware/sharp

Shared Sharp AQUOS OEM hardware abstractions, AIDL HALs, AquosParts, and SELinux policies.
Designed to be SoC-agnostic and ROM-agnostic (LineageOS 23.2 & pure AOSP compatible).

## Layout
- `aidl/lights/` — Source-built AIDL Lights HAL (`android.hardware.lights-service.sharp`)
- `interfaces/` — Sharp / vendor interface definitions
- `parts/` — `AquosParts` (IGZO 120Hz, VeilView, Touch sampling, FPC home gestures)
- `sepolicy/` — Shared Sharp hardware SELinux policies
