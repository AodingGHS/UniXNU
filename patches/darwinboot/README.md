# DarwinBoot handoff patch

`drivers/DarwinBoot` is the UniXNU/DarwinBoot submodule. The chenfeng27 port
carries a working-tree change in it that cannot be committed to the submodule:
the upstream submodule repository is read-only for this fork and no writable
fork of it exists.

`chenfeng-handoff.patch` is the exact `git diff` of that working tree at the
time of this branch:

    cd drivers/DarwinBoot && git apply chenfeng-handoff.patch

Contents: reboot-to-fastboot (AOSP bootloader control block in the misc
partition) and the DarwinBreadcrumb helper.
