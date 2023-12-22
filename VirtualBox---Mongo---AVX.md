How did I solve the AVX for Mongo 6.0.12 docker image.
Following page helped:  https://forums.virtualbox.org/viewtopic.php?f=25&t=99390

1) Disabled BIOS protection in BIOS
2) Disable Memory Integrity Check (MIC)
3) Disabled Hyper-V in Windows

Rebooted
