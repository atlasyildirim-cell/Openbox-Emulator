# OpenBox Emulator

**Your Device. Your OS. Your Virtual World.**

OpenBox is an early hybrid virtualization dashboard: a local web interface backed by Python and QEMU. It creates QCOW2 virtual disks, boots x86-64 guest operating systems, stores user test files in a separate vault, and manages disk snapshots.

> **Status: 0.3.1-alpha.** This is an initial development build, not a polished or security-certified product.

## Current features

- Local web dashboard at `http://127.0.0.1:8765`
- Create and delete virtual machines
- Configure guest RAM, CPU count, and QCOW2 disk size within fixed limits
- Upload an operating-system ISO (maximum 8 GiB)
- Start and stop QEMU virtual machines
- Start with the installer ISO or boot from the virtual disk
- Import arbitrary test files into a per-VM file vault (maximum 100 MiB each, up to 50 files)
- Create, list, and restore QCOW2 snapshots while the VM is stopped
- Guest networking disabled by default; no host folders, USB devices, or clipboard are shared
- Backend binds to loopback only (`127.0.0.1`)

## Requirements

- Python 3.10 or newer
- QEMU with `qemu-system-x86_64` and `qemu-img` available in `PATH`
- A desktop environment for QEMU's display window
- A CPU/host operating system capable of running QEMU

QEMU installation differs by operating system. Install QEMU from its official distribution for your platform, then confirm both commands work:

```bash
qemu-system-x86_64 --version
qemu-img --version
```

If the executables are not in `PATH`, set `OPENBOX_QEMU_BIN` and `OPENBOX_QEMU_IMG` to their full paths before starting OpenBox.

## Run on Linux

```bash
./run-linux.sh
```

Then open `http://127.0.0.1:8765` in your browser.

## Run on Windows

Double-click `run-windows.bat`. The script creates a Python virtual environment, installs the Python dependencies, and starts the local server. Then open `http://127.0.0.1:8765`.

## Important usage notes

1. Create a VM and attach a bootable x86-64 ISO.
2. Press **Start** and choose to boot from the ISO.
3. Complete the OS installation in the QEMU window.
4. Stop the VM, then start it again and choose to boot from the virtual disk.
5. Create a snapshot while the machine is stopped before experimenting.

The file vault currently stores imported files on the host in a separate per-VM directory. It does **not** yet mount those files inside the guest. A later release can add a controlled virtual transfer disk. ZIP files are never automatically extracted by OpenBox.

The first release uses QEMU's TCG software emulation for broad compatibility. It can be slow, especially for modern desktop operating systems. Windows 11 may additionally require virtual TPM 2.0 and UEFI/Secure Boot support, which are not implemented in this alpha release.

## Data layout

```text
openbox-emulator/
├── backend/server.py
├── frontend/index.html
├── frontend/style.css
├── frontend/app.js
├── data/                 # VM disks, ISO images, imports and logs
├── requirements.txt
├── run-linux.sh
└── run-windows.bat
```

## Security model and limitations

- OpenBox binds its control API to localhost and rejects non-local Host headers.
- The guest starts with `-nic none`; no network device is attached.
- No host filesystem shares, USB passthrough, clipboard sharing, or guest-agent integration are configured.
- Imported files are stored as opaque files. The application does not execute them or unpack archives on the host.
- Upload limits and VM resource limits are enforced by the backend.
- A virtual machine is an isolation boundary, not a guarantee of zero risk. Keep QEMU and the host OS updated. Do not run OpenBox as administrator/root. Use a dedicated test machine for untrusted samples.
- Stopping a VM terminates its QEMU process; this is not equivalent to a clean guest shutdown and may lose unsaved guest data. Prefer shutting down from inside the guest OS.
- Snapshots are local rollback aids, not backups. Keep separate backups of important data.

## Roadmap

- [x] Local dashboard and Python API
- [x] QCOW2 VM creation and basic QEMU lifecycle
- [x] ISO upload and boot selection
- [x] Isolated host-side file vault
- [x] Offline snapshot create/list/restore
- [ ] Controlled guest file-transfer disk
- [ ] VM console streamed into the browser
- [ ] More complete UEFI and virtual TPM support
- [ ] VM resource usage monitoring
- [ ] Automated test suite and signed release packages

## License

MIT. See [LICENSE](LICENSE).
