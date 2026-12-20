# TCPView 4.19 Download for Windows (x64)

![version](https://img.shields.io/badge/version-4.19-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-1.5_MB_ZIP-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

**TCPView 4.19** lists every TCP and UDP endpoint on a Windows machine, maps each connection to the process that owns it, and refreshes the view once per second.

<p align="center">
  <a href="https://github.com/tcpkit/TCPView/releases/tag/4.19" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-TCPView_4.19_%C2%B7_1.5_MB_ZIP-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download TCPView">
  </a>
</p>

| | |
|---|---|
| **Version** | 4.19 |
| **OS** | Windows 11, Windows 10, Windows 8.1, Windows 7; Server 2016+ |
| **License** | Freeware (Microsoft Sysinternals) |
| **Size** | 1.5 MB (ZIP) |
| **SHA-256** | published in the release assets |

## Description

`netstat` prints a snapshot. TCPView keeps the snapshot live: rows appear when a connection opens, change state when it moves through SYN_SENT, ESTABLISHED or TIME_WAIT, and disappear when it closes. The endpoint column shows the local address and port, the remote address and port, the state and the owning process with its PID.

That mapping is the reason the tool exists. A port number alone says nothing; a process name answers the question. When a machine holds an unexplained connection to an external address, sorting by process name shows whether it belongs to a browser, a backup agent, a remote-management service or something that should not be there.

Rows can be closed from the interface, and the owning process can be terminated. Closing a connection sends a reset and is useful when a stuck session blocks a service restart; killing the process is the heavier option. Both actions need rights over the target process, which in practice means running as administrator on a machine where other users are logged in.

UDP endpoints are listed too, though they have no state and show `*:*` on the remote side until traffic appears. That is normal: UDP is connectionless, and the table reflects it.

Logging writes the current view to a file, either once or continuously. The continuous mode is what makes the tool useful after an incident: a connection that existed for thirty seconds at 03:14 is still in the log, even though it is gone by morning. Address resolution and whois lookup help identify the remote side without leaving the window.

## Works with

| | |
|---|---|
| Operating systems | Windows 11, 10, 8.1, 7; Server 2016 and newer |
| Architecture | x86 and x64 (`TCPView.exe` and `TCPView64.exe`) |
| RAM | 64 MB free |
| Disk | about 2 MB |
| Rights | standard user to view; administrator to close connections or kill processes |
| Dependencies | none, no runtime |

The 64-bit executable is the one to run on Windows 11. The 32-bit build remains useful on older systems and on a 32-bit Server installation.

## Install

1. Download `TCPView.zip` from the release.
2. Unblock the archive (file properties → **Unblock**) or run `Unblock-File`.
3. Extract it to a folder such as `C:\Tools\TCPView`.
4. Run `TCPView64.exe`. No setup, no service, no driver.
5. Optionally enable **Options → Always On Top** and **Show Unresolved Addresses** for a cleaner first view.

The program stores its settings in the registry under the current user, so a copied folder keeps no configuration. On a shared machine, each account gets its own window layout and filters.

## Silent install

There is no installer. A scripted deployment is a copy plus a shortcut:

```powershell
Expand-Archive -Path .\TCPView.zip -DestinationPath C:\Tools\TCPView -Force
Unblock-File C:\Tools\TCPView\TCPView64.exe
Start-Process C:\Tools\TCPView\TCPView64.exe
```

For a recurring check, create a scheduled task that starts the tool at logon with the highest privileges, or run it from a USB stick. Because it is portable, nothing has to be removed after the diagnostic session: delete the folder and the tool is gone.

## Verify the download

```powershell
Get-FileHash .\TCPView.zip -Algorithm SHA256
Get-AuthenticodeSignature .\TCPView64.exe | Format-List Status, SignerCertificate
```

Compare the hash with `SHA256SUMS.txt` in the release assets, and check that the extracted executable is signed by Microsoft with a valid status. The signature matters more than usual here: TCPView is a popular name, and modified builds that bundle a miner or a backdoor circulate on download sites.

## Troubleshooting

**Process names are blank.** The tool cannot read the process list without sufficient rights, or the process exited between refreshes. Run as administrator and refresh.

**A connection cannot be closed.** The owning process is protected (a system service or an endpoint-protection agent). Stopping the service is the only route; the tool reports the failure rather than forcing it.

**UDP rows show `*:*`.** That is the expected representation of a connectionless endpoint. Traffic and state appear only when datagrams are sent or received.

**Address resolution is slow.** Reverse DNS for every row can take seconds on a large table. Turn off resolution, work with raw addresses, and enable it only for the rows that matter.

**The list scrolls too fast to read.** Set the refresh interval to two or five seconds, or pause the update, before taking a screenshot for a ticket.

## FAQ

### Is TCPView free?

Yes. It is a free Sysinternals utility, with no licence key and no paid edition.

### Does it need installation?

No. The ZIP contains two executables; run the 64-bit one and close it when finished.

### How is it different from netstat?

`netstat` prints a static list. TCPView refreshes continuously, resolves names, maps connections to processes and lets you close a connection or kill the process from the same window.

### Does it block or filter connections?

No. It observes and can close an existing connection; it does not act as a firewall.

Open the tool on the machine under investigation, sort by process, and read the remote addresses before you close anything.
