Weekly Breach Investigation
Breach: BlueNoroff — ClickFix‑Style Phishing Kit (Zoom & Teams Impersonation)
Analyst: Jamal Mahmoad
Date: 2026‑07‑25

Summary

North Korean threat group BlueNoroff has developed an active phishing kit that impersonates Zoom and Microsoft Teams to deliver malware through social engineering and typosquatted domains.
The campaign abuses trust by hijacking legitimate Telegram accounts of cryptocurrency professionals, sending fake Calendly meeting links that redirect victims to cloned videoconferencing pages.
Once victims grant webcam permissions, their video feed and browser data are harvested, and malware is deployed via a fake “SDK update.”

Attack Flow

Compromised Telegram accounts send trusted meeting invites.

Victims redirected to fake Zoom/Teams domains.

Webcam stream captured via mediasoup WebRTC.

Fake “mic not working” prompt triggers ClickFix payload.

Browser fingerprinting identifies crypto wallets and extensions.

Telegram session tokens stolen and reused for further propagation.

Payloads compatible with Windows and macOS.

MITRE ATT&CK

Initial Access: Phishing via Trusted Contact (T1566)

Execution: Malicious Script / PowerShell / Shell (T1059)

Credential Access: Telegram Session Hijacking (T1555)

Collection: Browser & Wallet Reconnaissance (T1119)

Exfiltration: Telegram Bot Channel “Aurora” (T1041)

Mitigation

Verify meeting links and domain authenticity.

Restrict Telegram session persistence and monitor API tokens.

Block typosquatted domains and inspect WebRTC traffic.

Educate employees on fake SDK update lures.

Analyst Notes

BlueNoroff’s phishing kit represents a refined, self‑propagating attack model, combining social trust abuse and crypto wallet targeting.
The campaign’s use of AI‑generated faces, notarized installers, and Telegram‑based exfiltration shows advanced operational maturity
Organizations in the Web3 and finance sectors should treat communication channels and identity trust as critical parts of their security posture
