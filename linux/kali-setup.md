# Kali Linux Setup (UTM on Apple Silicon)

## Environment
- Host: MacBook (Apple Silicon, ARM64)
- Hypervisor: UTM (QEMU backend, Virtualize mode)
- Guest: Kali Linux 2026.2 ARM64

## Setup steps
1. Install UTM (`brew install --cask utm`)
2. Download Kali installer ARM64 image from kali.org/get-kali
3. Verify SHA256 checksum before installing
4. Create VM: Virtualize > Linux > Boot from ISO image
5. Config: 4GB RAM, 64GB storage, OpenGL acceleration off
6. Boot and run installer

## Notes / gotchas
- Don't double-click the .iso in Finder — mount it through UTM, not macOS
- Graphical installer can hang on a black screen during video mode switch on some QEMU display configs — text-mode "Install" is a lighter fallback
- x86_64 vs ARM64 image matters: wrong architecture won't boot under Virtualize

## Next up
- [ ] Complete base install
- [ ] Shell fundamentals: pipes, redirects, grep/find/awk/sed
- [ ] File permissions & SUID/SGID enumeration
- [ ] Process & network inspection (ps, ss, systemctl)
