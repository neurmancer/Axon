# NeurOS integration

Axon is included by the `neuros-apps` package in the NeurOS development ISO.
The distribution recipe lives at
`/home/neuro/real_home/NeurOS/NeurOS-Packages/packages/axon/` on the development
machine. It pins commit `c7f342f9ff4fafcbf989ce1419c165b4d08c8c24`; this
checkout may contain newer work, so compare changes before repinning and
rebuilding. Pacman remains available and Axon depends on the matching libalpm
ABI. The package's unprivileged checks passed; actual installation, signed full
upgrades and recovery remain to be checked on a disposable NeurOS installation.
See the distribution's `NOTES.md` for the current plan.
