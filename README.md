# Kerberos

Card reader CLI for SSO lookups.

## Usage

```bash
kerberos -h
```

### Key

Get a key from starting a new meeting in: [`karon.datasektionen.se`](https://karon.datasektionen.se/).

### Dependencies

#### Linux

- `libnfc`
- `pcsc-lite`
- `pcsc-tools`

Start the PC/SC daemon:

```bash
sudo systemctl start pcscd
```

#### Windows/macOS

No dependencies

## How to run on Nix

Enter development shell with `nix develop`. This provides necessary files to build the project. To see if the project successfully builds, run `cargo build`.
//TODO, build with nix

Grab pcsc-daemon with your favorite package manager and start it with `sudo systemctl start pcscd`. 

Plug in the card scanner and check if some kernel module isn't taking control of it for themselves. Use `lsusb` to find the card scanner ID and then the command `pcsc_scan` to see if the card scanner is successfully detected.

Get a meeting id from a dSys, or if you have access do it via Karon, and run `RUST_LOG=INFO cargo run -- -k "<meeting_id>" -s https://karon.datasektionen.se`

### Troubleshooting
<details>
<summary>My pcsc_scan does not detect the device</summary>

If `pcsc_scan` does not work, it might be because some kernel module is taken over control of the USB device. One way to work around this is to disable them. 

First, check if you have some kernel modules that might take over the USB device with `lsmod | grep -E 'pn53|nfc'`.

You might have to blacklist kernel modules, which in NixOS it's something like below in your configuration. 

```nix
boot.blacklistedKernelModules = [ "pn533" "pn533_usb" "nfc" ];
```

Rebuild your system and check with pcsc_scan again.

For non-NixOS systems, good luck.
</details>
