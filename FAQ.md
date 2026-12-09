# Questions about the post-quantum news

These are the questions people asked most in the week after December 2, 2026. I've only answered with what my tests and the sources in the [README](README.md#sources) support. Everything here is as of December 7, 2026.

## Is this real, or just hype?

The NSA's press release from December 2, 2026 is real and it's on nsa.gov. It advises the people who run America's national security systems to move to post-quantum cryptography immediately. It says companies it calls frontier SI companies reported discoveries that affect some of the encryption in use today, and the joint statement from the same day spells SI out as super intelligence, so these are AI companies.

The same day, the NSA, the White House's cyber office (ONCD) and CISA said together that their current assessment is that these advances aren't an immediate and widespread threat. I couldn't find any government text that says a specific method is broken.

What the NSA's notice does say is that encrypted traffic is being recorded now to be opened later (harvest now, decrypt later). That's why the key exchange is the part I tested.

## Is RSA 2048 broken?

Nothing official says so. The NSA's press release and the joint statement don't mention RSA or P-256 at all. When I searched both pages for those names I got zero results.

RSA is classical, like X25519. It's built on a different maths problem, but a large enough quantum computer breaks both. For the key exchange, the replacement is the same one, ML-KEM, which NIST published as a standard (FIPS 203) in August 2024.

Some people have read more into the news. Filippo Valsorda, a well-known cryptographer, reads the NSA's advisory as a sign that the 256-bit version of the classical maths, which includes X25519, is likely broken or significantly weaker than we thought. That's his own reading and the NSA hasn't confirmed it. Mozilla says the details weren't disclosed to it but it understands there has been an advance in breaking encryption on ordinary computers, and it didn't name the system.

## Do quantum computers that can do this exist yet?

Not that anyone has shown. Google estimated in March 2026 that breaking the 256-bit version of that maths would take fewer than half a million qubits, and Google's own Willow chip has 105. Experts surveyed for the Global Risk Institute's report this year put the chance of a quantum computer that can break today's encryption at 28 to 49 percent within 10 years.

## Do I need to do anything?

For most people, no. Every browser I tested (Chrome, Edge, Firefox, Brave, Opera, Vivaldi and DuckDuckGo) was already on the hybrid with nothing changed. For the orange tiles with no switch, a change would arrive as a normal app update, so leave automatic updates on.

There are four changes you can make yourself, and they're all in the [README](README.md): the Windows setting (a short lab test for me, and leave it alone on a work PC), and on a home server the Bitwarden lite setting, a fixed Tailscale version and a newer proxy.

## What about my bank?

Your bank's website is something you can check yourself. Open it in Chrome, press F12, open the tab with Security in its name and read the Connection line. If it says MLKEM, that site is on the hybrid. If it doesn't, the work is on the bank's servers.

Changing your password or calling your bank doesn't change that line. Banks aren't on my board, and I'm not rating any.

## Should I change my passwords, 2FA codes or passkeys?

Changing a password doesn't change the key exchange, so it does nothing for this news. Your six-digit sign-in codes and your passkeys (the sign-ins that use your fingerprint or PIN) aren't part of the key exchange, so neither can be recorded now and opened later.

Password managers lock your vault on your device with AES before it's sent. On my test PC, before I signed in, the Bitwarden, 1Password and LastPass apps, browser extensions and web vaults all reached their sign-in servers on the hybrid.

## Are my files, backups and encrypted drive safe?

Files that stay on your PC never travel over the internet, so there's nothing to record. BitLocker on Windows and FileVault on a Mac lock the drive with AES, and NIST says AES is quite likely to remain secure for decades to come.

## Is my VPN safe?

It depends on the VPN and its version. Plain WireGuard is classical by design (a 148-byte hello and a 92-byte reply). Tailscale 1.106 adds ML-KEM to WireGuard's key exchange, and in my test the hello grew to 1,348 bytes and the reply to 1,196 bytes. Both ends need to be on 1.106 or newer, because the older end decides.

I didn't measure Cloudflare WARP, NordVPN, Surfshark, ExpressVPN or Proton VPN. They're on the board in grey with their own dated statements. On your own VPN's page, look for post-quantum said about the tunnel itself, whether it's on by default, and which app version each end needs.

A VPN tunnel also doesn't upgrade the apps inside it. With Cloudflare WARP on, a plain curl request through the tunnel still used X25519 to the site.

## What about Bitcoin?

I'm not telling anyone to buy or sell. Bitcoin and Ethereum prove who owns a coin with a signature built on the same family of maths as X25519.

Nine Bitcoin developers wrote on December 3, 2026 that they're making post-quantum signatures in Bitcoin their top priority, and that they're not aware of any concrete attacks. A bank can change its own servers, but Bitcoin needs its whole network to agree on a change first.

The Ethereum Foundation wrote on December 6, 2026 about a different curve, BN254, used by some apps on Ethereum. It said Ethereum's main network is not at risk and that ether and tokens held in ordinary wallets are not affected.

## What happens on March 15?

Google said on December 3, 2026 that from March 15, 2027, Chrome intends to stop trusting certificate authority keys that use P-256. If Chrome goes ahead, a site whose certificate leads back to a P-256 signing key would get a full-page warning.

You don't need to change anything. If a site shows that warning after March 15, the fix is on the site's side.

In my lab on December 7, the certificates for google.com and cloudflare.com were both signed by P-256 keys from Google Trust Services. Chrome says it has contacted every affected authority, and Google Trust Services wrote in December that it's moving to larger keys and will revoke its P-256 ones on or before March 15, 2027. Let's Encrypt's chain, as I checked it on December 7, doesn't lead back to a P-256 signing key, and Let's Encrypt wrote on December 3 that its elliptic-curve roots and intermediates use 384-bit keys.

## Someone called about this news and asked me to secure my account

Treat that call or email as a scam. A real upgrade arrives as a normal software update. Nobody needs you to move money, read out a code or a crypto wallet's recovery words because of this news, and changing a password or calling your bank fixes nothing in it.

## What about WhatsApp, Signal and iMessage?

Chat apps have a second lock called end-to-end encryption, where only your device and the other person's can open the message. Signal says it added post-quantum protection to that layer in two steps, in 2023 and from October 2025. Apple says iMessage has had it since iOS 17.4.

For WhatsApp chats, the EFF wrote on December 3, 2026 that WhatsApp hasn't upgraded yet and that Meta confirmed a rollout is in progress. WhatsApp's own connections to Meta on my phone were mixed, with four of the five I could match by name on X25519. Those connections are separate from your chats.

## Is my email safe?

I tested the hop from a mail app to the provider, stopping before any sign-in. Gmail picked the hybrid for sending and for reading. Yahoo picked the hybrid for sending and X25519 for reading. Outlook.com and Office 365 picked P-384 for both, even though my test offered the hybrid, so the server made that choice. I couldn't measure how mail travels between providers from here.
