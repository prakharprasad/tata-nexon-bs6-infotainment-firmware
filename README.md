# Tata Nexon BS6 Infotainment Firmware

Software update **R15.40** for the 7-inch touchscreen in the Tata Nexon BS6 facelift, sold from January 2020 to September 2023.

**The file is Tata Motors' own, unmodified.** It is exactly the same file as the one on Tata Motors' software server.

> [!CAUTION]
> **Disclaimer.** The file is Tata Motors' official release. This repository is independent of Tata Motors and Harman and is not endorsed or supported by them. The firmware belongs to its owners; no licence to it is granted or implied. It is provided as-is, without warranty of any kind, and installing it is at your own risk. Tata Motors' infotainment manual says infotainment servicing should be done only at authorised Tata Motors service centres and excludes unauthorised servicing from warranty. If your warranty matters, let the dealer do it. Not legal advice. Trademarks belong to their owners.

## Compatibility

<img src="images/nexon-7-inch-infotainment.jpg" width="520" alt="Tata Nexon 7-inch touchscreen on the dashboard, with its control panel below">

*Tata Nexon, January 2020 – September 2023.*

- ✅ **Tata Nexon BS6 facelift**, January 2020 – September 2023, with the 7-inch touchscreen
- ❌ The all-new Nexon from September 2023 (10.25-inch screen)
- ❌ Files for other models, such as `TATA_X445_…`. Never use them on a Nexon.

Open **Settings → Software Details** to see what your car runs today; it shows the version and release date. If it already reads R15.40, you don't need this file.

## Download

Get it from the [release page](https://github.com/prakharprasad/tata-nexon-bs6-infotainment-firmware/releases/tag/v15.40-M25281A).

| Detail | Value |
|---|---|
| **File** | `TATA_NexonMCE_R15.40_M25281A.sqfs` |
| **Version** | R15.40, released 7 July 2025 |
| **Size** | 471,392,256 bytes (471 MB) |

<details>
<summary><b>Check your download</b></summary>

The file's fingerprint must match this exactly. If it doesn't, download it again.

```text
72b28935fe4850089591bb628ec86362f5ed617b1b7b295762cc8866d4e27d42
```

```bash
# Mac / Linux
shasum -a 256 TATA_NexonMCE_R15.40_M25281A.sqfs
```

```powershell
# Windows PowerShell
Get-FileHash .\TATA_NexonMCE_R15.40_M25281A.sqfs -Algorithm SHA256
```

</details>

## Install

> [!NOTE]
> Tata Motors' service centres normally do this. These steps are for owners doing it themselves.

1. Copy the file to a USB stick formatted FAT32, with the name unchanged.
2. Switch the infotainment on. The engine doesn't need to be running.
3. Get to the update screen, either way:
    - Press **Source**, **Seek Up** and **Back** together, then tap **Update** on the **Software Reflash** screen.
    - Or, on cars without those buttons, open **Settings → Software Details** and tap **Update**.
4. The car asks for the USB stick — insert it.
5. Select the file, then confirm with **Yes**. **Authentication in Progress** shows while the car checks it.
6. Leave the car alone until it restarts. Don't switch the ignition on and don't pull the stick out. It can take up to half an hour.

When it's back, open **Settings → Software Details** and check it reads R15.40.

<details>
<summary><b>If something goes wrong</b></summary>

- **The update screen doesn't appear:** stop and ask your dealer.
- **"No USB Connected.":** the car can't see the stick. Re-seat it.
- **"Low Battery!! Software cannot be Updated.":** the battery is too low. Sort that out first.
- **An "Error" popup after "Authentication in Progress":** the car rejected the file. Check it against the fingerprint above. If it matches, ask your dealer.
- **The update stops partway:** note what the screen says and call your dealer. Don't experiment.

</details>
