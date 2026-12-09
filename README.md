# Which of your apps have post-quantum encryption: my test results

This page goes with my video on post-quantum encryption. It has the full results board, how I tested, the commands I ran and the sources I quoted, so you can check the same things on your own PC, phone and home servers. Questions people asked about the news are answered in [FAQ.md](FAQ.md).

All results are as of December 7, 2026. Apps and servers get updated all the time, so a tile that was classical on that day can be hybrid next week.

▶️ Video: https://youtu.be/zzPvV1FQ5ts

## What I tested and how

I tested 43 things people use every day, and for 9 more I could only go by what the maker says. Every result comes from one PC, one phone and my own devices:

- The PC is a Windows 11 Pro test PC in my lab (build 26300.9974, fully updated on December 7). Every app was opened on it with Wireshark running, and for the apps that need an account I stopped at the sign-in screen.
- The phone is my own Pixel 9 Pro XL on the Android 18 beta. My router recorded only how each of its connections started while I opened each app for a few seconds.
- The devices around the house (an NVIDIA Shield, TP-Link plugs and Samsung appliances) were also listened to from my router.
- The home server software ran on an Ubuntu Server 24.04 lab server, fully updated on December 7, with nothing opened to the internet. I connected to each server with OpenSSL 3.5.5 and read which key exchange it picked.
- The mail servers were tested the way a mail app connects, stopping before any sign-in. No account was used and no mail was sent.

What I read in every test is the key exchange, the step where your app and the server agree on a secret key. That's the step that can be recorded today and opened later. A green tile only means the key exchange was on the hybrid. It doesn't mean the app can't be broken some other way, and an orange tile isn't a sign that anyone is reading that connection.

## The results board

24 were on the hybrid (X25519MLKEM768 or another post-quantum hybrid), 19 were classical, and 9 are the makers' own statements, which I couldn't measure.

Hybrid means the app used a classical method and ML-KEM together, so someone would have to break both. Classical means X25519, P-256, P-384 or RSA alone. "You can change this" marks the 4 changes you can make yourself (one of them, a newer proxy, covers two tiles).

| Group | Tile | Result | What was picked / note |
|---|---|---|---|
| Browsers (PC) | Chrome | hybrid | X25519MLKEM768 |
| Browsers (PC) | Edge | hybrid | X25519MLKEM768 |
| Browsers (PC) | Firefox | hybrid | X25519MLKEM768 (Firefox calls it mlkem768x25519) |
| Browsers (PC) | Brave | hybrid | X25519MLKEM768 |
| Browsers (PC) | Opera | hybrid | X25519MLKEM768 |
| Browsers (PC) | Vivaldi | hybrid | X25519MLKEM768 |
| Browsers (PC) | DuckDuckGo | hybrid | The page was on X25519MLKEM768; its own helper connection was classical |
| Windows (PC) | Windows (Schannel) | classical | X25519. PowerShell, curl and other programs that use Windows' own encryption code. You can change this (see below) |
| Windows (PC) | Spotify (Windows) | hybrid | X25519MLKEM768 on all its connections |
| Windows (PC) | Discord | hybrid | X25519MLKEM768 on its sign-in screen; its updater was classical (TLS 1.2, X25519) |
| Windows (PC) | Zoom | classical | It offered only X25519 |
| Windows (PC) | Steam | classical | X25519, and P-384 for its download servers |
| Windows (PC) | Teams | classical | Teams offered the hybrid, Microsoft's servers answered with P-384. Its CDN connections were hybrid |
| Windows (PC) | New Outlook | classical | Same as Teams: offered the hybrid, the server answered with P-384. Its CDN connections were hybrid |
| Phone | Chrome (Android) | hybrid | X25519MLKEM768 |
| Phone | YouTube (Android) | hybrid | X25519MLKEM768 |
| Phone | Gmail (Android) | hybrid | X25519MLKEM768 |
| Phone | Instagram (Android) | hybrid | X25519MLKEM768 |
| Phone | Outlook (Android) | classical | The app offered the hybrid, Microsoft's servers asked for P-384 |
| Email (app to provider) | Gmail mail servers | hybrid | X25519MLKEM768 for sending (smtp.gmail.com:587) and for reading (imap.gmail.com:993) |
| Email (app to provider) | Yahoo Mail (mixed) | classical | Mixed: hybrid for sending (smtp.mail.yahoo.com:587), X25519 for reading (imap.mail.yahoo.com:993) |
| Email (app to provider) | Outlook.com + Office 365 | classical | P-384 for both sending and reading, even though my test offered the hybrid |
| Messaging | WhatsApp (Android, mixed) | classical | WhatsApp's own connections to Meta: 4 of the 5 I could match by name used X25519. These are separate from your chats |
| Messaging | Signal chats | not measured | Signal's statement: post-quantum protection added in 2023 and from October 2025 |
| Messaging | iMessage | not measured | Apple's statement: post-quantum protection since iOS 17.4 |
| Messaging | iPhone (iOS 26) | not measured | Apple's statement: version 26 offers the hybrid automatically. I can't test an Apple device here |
| Messaging | WhatsApp chats | not measured | Rollout in progress, as Meta confirmed to the EFF |
| Password managers (PC) | Bitwarden | hybrid | App, browser extension and web vault reached their sign-in servers on the hybrid, before sign-in |
| Password managers (PC) | 1Password | hybrid | Same as Bitwarden; its update server was classical |
| Password managers (PC) | LastPass | hybrid | Same as Bitwarden |
| VPNs | WireGuard | classical | Classical by design: X25519, hello 148 bytes, reply 92 bytes |
| VPNs | Tailscale 1.106 | hybrid | hybrid-pq: hello 1,348 bytes, reply 1,196 bytes, with both ends on 1.106 |
| VPNs | Cloudflare WARP | not measured | Cloudflare's statement: the app's tunnel uses post-quantum key agreement |
| VPNs | NordVPN | not measured | NordVPN's statement (see sources) |
| VPNs | Surfshark | not measured | Surfshark's statement: post-quantum protection on WireGuard since January 2026, and a fully post-quantum WireGuard on iOS and macOS since October 2026 (see sources) |
| VPNs | ExpressVPN | not measured | ExpressVPN's statement (see sources) |
| VPNs | Proton VPN | not measured | Planned, no date given: Proton VPN's April 2026 roadmap lists laying the groundwork for post-quantum encryption (see sources) |
| Devices | NVIDIA Shield | classical | Its Android TV system offered only classical key exchanges for its online check with Google, and used X25519 |
| Devices | TP-Link plugs | classical | RSA key exchange on TLS 1.2 |
| Devices | Samsung appliances | classical | P-256 on TLS 1.2 |
| Home servers | nginx, Ubuntu package | classical | X25519 (nginx 1.24.0, OpenSSL 3.0.13). You can change this: a newer proxy |
| Home servers | Caddy | hybrid | X25519MLKEM768 (Caddy v2.11.9, default settings) |
| Home servers | Nginx Proxy Manager | hybrid | X25519MLKEM768 (NPM 2.17.1, OpenSSL 3.5.7) |
| Home servers | nginx Docker image | hybrid | X25519MLKEM768 (nginx 1.31.10, OpenSSL 3.5.9) |
| Home servers | Vaultwarden (mixed) | classical | X25519 on its own HTTPS and behind Ubuntu's nginx; hybrid behind Caddy, the nginx image and NPM. You can change this: a newer proxy |
| Home servers | Bitwarden lite | classical | TLS 1.2 only by default (X25519). You can change this: one setting, see below |
| Home servers | Tailscale Docker :latest | classical | The `latest` tag was still 1.104.7 on December 7. You can change this: pin the version |
| Home servers | Proxmox VE 9 | hybrid | X25519MLKEM768 on the web page out of the box (9.2.2, and 9.3.1 after updates) |
| Home servers | OpenWrt | classical | X25519 on the router's web page (OpenWrt 25.12.6, Mbed TLS 3.6.7) |
| Home servers | Ubuntu 24.04 SSH server | hybrid | Post-quantum hybrid, a different method: sntrup761x25519-sha512 (OpenSSH 9.6p1) |
| Home servers | Windows SSH client | classical | curve25519-sha256 (OpenSSH_for_Windows_9.5p2). Microsoft's preview picks the hybrid |
| Home servers | Windows OpenSSH preview | hybrid | Post-quantum hybrid, a different method (OpenSSH_for_Windows_10.4p1): sntrup761x25519-sha512 against Ubuntu 24.04's server, mlkem768x25519-sha256 against a 10.2 server |

## Check a site yourself in Chrome

You can check any site you log into, your bank's included, with nothing installed.

1. Open the site in Chrome and press F12.
2. Open the tab with Security in its name (Security, or Privacy and security). If you don't see it, it may be hiding behind the two arrows (>>) at the top of the panel.
3. Read the Connection line. On cloudflare.com mine said `TLS 1.3, X25519MLKEM768, and AES_128_GCM`.

If the Connection line says MLKEM, that site is on the hybrid. If MLKEM isn't there, the work is on the site's servers, and changing your password won't change that line.

In Firefox the same thing is under F12 > Network > click a request > Security, where the Key Exchange Group reads `mlkem768x25519` on the hybrid.

## Read the key share in Wireshark

This is how I read every app on the PC. Wireshark 5.0.0 names the hybrid by its name, X25519MLKEM768 (4588), and older versions may show it as a number.

Display filter for the two handshake messages, the app's Client Hello and the server's Server Hello:

```
tls.handshake.type == 1 || tls.handshake.type == 2
```

The columns I added (right click a field > Apply as Column, or Preferences > Columns):

| Column | Field |
|---|---|
| Server name (SNI) | `tls.handshake.extensions_server_name` |
| Key share group | `tls.handshake.extensions_key_share_group` |
| Key exchange length | `tls.handshake.extensions_key_share_key_exchange_length` |

The Client Hello lists what the app offered and the Server Hello shows what the server picked. If the server sends a Hello Retry Request, it's asking the app to try again with a group the server prefers, which is how Teams, New Outlook and Outlook on Android ended up on P-384.

The same thing from the command line with tshark:

```
tshark -r capture.pcapng -Y "tls.handshake.type==1 || tls.handshake.type==2" -T fields -e tls.handshake.extensions_server_name -e tls.handshake.extensions_key_share_group -e tls.handshake.extensions_key_share_key_exchange_length
```

Group numbers and key share sizes you'll see:

| Group | Number | App's share | Server's share |
|---|---|---|---|
| X25519MLKEM768 (hybrid) | 4588 | 1,216 bytes | 1,120 bytes |
| X25519 | 29 | 32 bytes | 32 bytes |
| P-256 (secp256r1) | 23 | 65 bytes | 65 bytes |
| P-384 (secp384r1) | 24 | 97 bytes | 97 bytes |
| P-521 (secp521r1) | 25 | 133 bytes | 133 bytes |

Random numbers like 2570 in the offer are GREASE, filler that Chrome adds on purpose, not a real group.

## The Windows switch

Browsers bring their own encryption code, so they don't need this. PowerShell, curl and lots of other programs use the encryption code built into Windows (Schannel), and on Windows 11 that offers X25519, P-256 and P-384 by default, all classical. Microsoft added the hybrid in the May 2026 update (KB5089573 for 24H2 and 25H2, KB5095091 for 26H1), and Microsoft's own FAQ says it's off by default.

I've only run this for a short test in my lab and switched it back right after. On a work PC, leave this setting to whoever manages the PC. Microsoft's FAQ also notes that a Group Policy curve order overrides it.

Check what you have now (my test PC listed `curve25519`, `NistP256`, `NistP384`):

```powershell
Get-TlsEccCurve
```

Another quick check is Cloudflare's test page, where the `kex=` line names the key exchange. Before the switch mine said `kex=X25519`.

```powershell
(Invoke-RestMethod https://pq.cloudflareresearch.com/cdn-cgi/trace)
```

Switch it on in PowerShell run as administrator, then restart:

```powershell
Enable-TlsEccCurve -Name x25519_mlkem768 -Position 0
```

After the restart, the same PowerShell request to cloudflare.com offered X25519MLKEM768 first, and the server picked it.

If something stops working, switch it back, then restart again:

```powershell
Disable-TlsEccCurve -Name x25519_mlkem768
```

After that, `Get-TlsEccCurve` listed `curve25519`, `NistP256`, `NistP384` again and the request was back on X25519.

## Home servers

### The proxy: OpenSSL 3.5 or newer

nginx installed from Ubuntu 24.04's own packages, fully updated, picked X25519. The reason is OpenSSL: Ubuntu 24.04 comes with OpenSSL 3.0, and the hybrid arrived in OpenSSL 3.5, which Ubuntu 26.04 has. Behind Caddy, Nginx Proxy Manager or the nginx Docker image, the same page picked X25519MLKEM768 with nothing changed. To see which OpenSSL your server has:

```
openssl version
```

A self-hosted password manager follows whatever sits in front of it. Vaultwarden on its own HTTPS and behind Ubuntu's nginx was on X25519, and behind the other three it was on the hybrid.

### Bitwarden lite: BW_SSL_PROTOCOLS

Bitwarden lite (`ghcr.io/bitwarden/lite`, 2026.11.0 in my test) allows only TLS 1.2 by default, as its own nginx template shows (`ssl_protocols {{{String.Coalesce env.BW_SSL_PROTOCOLS "TLSv1.2"}}};`). The hybrid needs TLS 1.3, so I added TLS 1.3 to that one setting and Bitwarden lite picked the hybrid. A client that only speaks TLS 1.2 still connects with TLS 1.2.

In `settings.env`:

```
BW_SSL_PROTOCOLS=TLSv1.2 TLSv1.3
```

Or with docker run:

```
-e BW_SSL_PROTOCOLS="TLSv1.2 TLSv1.3"
```

Then recreate the container. Bitwarden's Lite deployment page lists the setting as "SSL version used by NGINX".

### Tailscale in Docker: pin the version

Tailscale says version 1.106 adds ML-KEM to WireGuard's key exchange, but only when both ends are on 1.106 or newer: with one device back on the old version, my pair went back to classical. On December 7 the image tagged `latest` was still 1.104.7, so I wrote the version number in place of `latest`:

```
tailscale/tailscale:v1.106.4
```

To check a connection, `tailscale status --verbose` shows `hybrid-pq` next to a peer that's on the hybrid.

### Test your own server

From a machine with OpenSSL 3.5 or newer (I used OpenSSL 3.5.5 in an Ubuntu 26.04 container):

```
openssl s_client -connect your-server:443 -servername your-server -groups X25519MLKEM768:X25519 -brief
```

On the hybrid it prints `Negotiated TLS1.3 group: X25519MLKEM768`. On a classical server it prints `Peer Temp Key: X25519, 253 bits`. Close it with Ctrl+C.

## Mail servers

This is the command form I used. It stops after the handshake, so no account is needed.

Sending (STARTTLS on 587), then type `QUIT`:

```
openssl s_client -starttls smtp -connect smtp.gmail.com:587 -crlf -brief
```

Reading (IMAP on 993), then type `a1 LOGOUT`:

```
openssl s_client -connect imap.gmail.com:993 -brief
```

This covers the hop from your app to your provider only. How mail travels between providers uses port 25, which was blocked on my connection, so I couldn't measure it.

## WireGuard and Tailscale sizes

WireGuard opens with a hello and a reply, and those two messages are the tunnel's own key exchange. Plain WireGuard's hello is 148 bytes and its reply is 92. On Tailscale 1.106 the hello is 1,348 bytes, which is the old 148 plus an ML-KEM-768 key (1,184 bytes) and a 16-byte tag. I worked out the reply's size before I captured it, 92 + 1,088 + 16 = 1,196 bytes, and it came back at 1,196 in 15 runs out of 15.

## Captures shown in the video

These are the screens from my lab that the video shows. The raw capture files aren't on this page.

- PowerShell and Chrome opening cloudflare.com on the test PC in Wireshark, PowerShell on X25519 and Chrome on X25519MLKEM768, and Chrome's Connection line for the same page
- `Get-TlsEccCurve`, the switch, and PowerShell's key share after it (X25519MLKEM768, 4588) and after the undo (X25519, 29)
- The key shares of all seven browsers
- Bitwarden, 1Password and LastPass (apps and browser extensions) in Wireshark, and their web vaults' Connection lines
- WhatsApp's five connections from my phone that I could match by name
- The mail server tests in a terminal
- Plain WireGuard (148 / 92 bytes), Tailscale 1.106 (1,348 / 1,196 bytes), a mixed 1.104 and 1.106 pair, the reply size worked out beforehand and the 15 runs, and the version behind the `latest` tag
- The Client Hellos of the NVIDIA Shield, the TP-Link plugs and the Samsung appliances
- The Connection line or key share for nginx from Ubuntu's packages (after a full update), the three proxies, Vaultwarden, Bitwarden lite, Proxmox VE and OpenWrt
- The certificate chains of google.com and cloudflare.com (both lead back to a P-256 signing key from Google Trust Services) and of Let's Encrypt (no P-256 signing key)

## Sources

Everything the video quotes, with the date on the page.

The news
- NSA press release, December 2, 2026: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/
- Joint statement from ONCD, NSA and CISA, December 2, 2026: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- Joint statement of nine companies, December 2, 2026: https://openai.com/index/joint-statement-post-quantum-cryptography/
- Matthew Prince on X, December 3, 2026 (06:52 UTC): https://x.com/eastdakota/status/2128381823898337691
- Cloudflare, "Cloudflare will be fully post-quantum in 2027", December 3, 2026: https://blog.cloudflare.com/project-quantum-leap/
- Mozilla, "Accelerating our post-quantum transition", December 3, 2026: https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- Filippo Valsorda, "What to Make of the NSA Advisory", December 2, 2026: https://words.filippo.io/nsa-advisory/

Quantum computers and the standard
- NIST, FIPS 203 (ML-KEM), published August 13, 2024: https://csrc.nist.gov/pubs/fips/203/final
- NIST, Post-Quantum Cryptography FAQs (AES): https://csrc.nist.gov/projects/post-quantum-cryptography/faqs
- Google Research, March 31, 2026 (fewer than 500,000 physical qubits): https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/
- Google blog, "Meet Willow, our state-of-the-art quantum chip", December 9, 2024 (105 qubits): https://blog.google/innovation-and-ai/technology/research/google-willow-quantum-chip/
- Global Risk Institute, Quantum Threat Timeline Report 2025, March 9, 2026 (28 to 49 percent within 10 years): https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/

Windows and apps
- Microsoft, "Windows, TLS 1.3 and Post Quantum Crypto FAQ", September 14, 2026 (updated September 28, 2026): https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389
- Microsoft, KB5089573, May 26, 2026: https://support.microsoft.com/en-us/servicing/os/windows-11/2026/05/may-26-2026-kb5089573-os-builds-26200-8524-and-26100-8524-preview
- Microsoft Security blog, "Accelerating the quantum-safe timeline", June 30, 2026 (products and services to post-quantum by 2029): https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/
- Zoom, "How to turn on post-quantum end-to-end encryption in Zoom Meetings", December 4, 2026: https://www.zoom.com/en/blog/post-quantum-encryption-zoom-meetings/

Messaging and password managers
- Signal, "Quantum Resistance and the Signal Protocol", September 19, 2023: https://signal.org/blog/pqxdh/
- Signal, "Signal Protocol and Post-Quantum Ratchets", October 2, 2025: https://signal.org/blog/spqr/
- Apple Security Research, iMessage PQ3, February 21, 2024: https://security.apple.com/blog/imessage-pq3/
- Apple Support 122756, June 25, 2026 (hybrid in version 26): https://support.apple.com/en-gb/122756
- EFF, December 3, 2026: https://www.eff.org/deeplinks/2026/12/what-weeks-cryptography-news-means-you
- Bitwarden, what encryption is used: https://bitwarden.com/help/what-encryption-is-used/

VPNs
- Tailscale changelog (1.106.3 on December 2, 2026; hybrid-pq label in 1.106.4 on December 3, 2026): https://tailscale.com/changelog
- WireGuard message sizes in Tailscale's wireguard-go code: https://github.com/tailscale/wireguard-go
- Cloudflare, WARP post-quantum, September 24, 2025: https://blog.cloudflare.com/post-quantum-warp
- ExpressVPN, November 12, 2026: https://www.expressvpn.com/product-features/quantum-resistant-encryption
- NordVPN, page dated December 7, 2026: https://nordvpn.com/blog/post-quantum-cryptography/
- Surfshark, "Surfshark launches post-quantum protection on WireGuard", January 19, 2026: https://surfshark.com/blog/surfshark-launches-post-quantum-protection-on-wireguard
- Surfshark, "Surfshark's WireGuard is now fully post-quantum secure", October 7, 2026 (iOS and macOS): https://surfshark.com/blog/post-quantum-secure-wireguard
- Proton VPN, 2026 spring and summer roadmap, April 27, 2026 (groundwork for post-quantum encryption, no date): https://protonvpn.com/blog/2026-spring-summer-roadmap

Devices
- Samsung Newsroom, January 6, 2026 (post-quantum in some appliances with screens): https://news.samsung.com/uk/the-first-step-to-a-quantum-safe-future-with-samsung-knox

Certificates and the March 15 date
- Google, "Keeping HTTPS Connections Safe in Chrome", December 3, 2026: https://blog.google/security/keeping-https-connections-safe-in-chrome/
- Google Trust Services, December 2026 issuing CA defaults, December 3, 2026 (updated December 7, 2026): https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults
- Let's Encrypt, "Cryptographic Algorithm Plans", December 3, 2026: https://letsencrypt.org/2026/12/03/crypto-algorithms

Home servers and SSH
- OpenSSL 3.5 beta announcement, March 25, 2025: https://openssl-library.org/post/2025-03-25-openssl-3.5-beta/
- Ubuntu 24.04 openssl package (read December 7, 2026): https://packages.ubuntu.com/noble/openssl
- Bitwarden lite nginx template, line 34 (read December 7, 2026): https://github.com/bitwarden/self-host/blob/main/bitwarden-lite/hbs/nginx-config.hbs
- Bitwarden lite deployment: https://bitwarden.com/help/install-and-deploy-lite/
- Mbed TLS roadmap (ML-KEM listed under Future): https://mbed-tls.readthedocs.io/en/latest/roadmap/
- OpenSSH and post-quantum: https://www.openssh.org/pq.html
- Win32-OpenSSH releases (the preview): https://github.com/powershell/win32-openssh/releases

Bitcoin and Ethereum
- Nine Bitcoin developers, Delving Bitcoin, December 3, 2026: https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166
- Ethereum Foundation, "A security warning about the BN254 curve", December 6, 2026: https://blog.ethereum.org/2026/12/06/bn254-security-warning
