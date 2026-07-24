# Weekly-Breach-Investigation--015
<img width="1254" height="1254" alt="unnamed" src="https://github.com/user-attachments/assets/94f48b9d-af83-4c69-ae70-6d929b270888" />

Breach: BlueNoroff — ClickFix‑Style Phishing Kit (Zoom & Teams Impersonation)
Analyst: Jamal Mahmoad
Date: 2026‑07‑25

Summary
"BlueNoroff threat actors weaponized a phishing kit to impersonate Zoom and Microsoft Teams."

"Campaign leverages hijacked Telegram accounts of trusted contacts to spread fake meeting links."

"Victims are tricked into granting webcam permissions and running a fake SDK update payload."

"The kit fingerprints browsers for cryptocurrency wallets before delivering malware."

Attack Flow
"Compromised Telegram accounts send Calendly meeting invites."

"Victims redirected to typosquatted Zoom/Teams domains."

"Webcam stream captured via mediasoup WebRTC."

"Fake mic/audio error prompts ClickFix payload execution."

"Browser fingerprinting identifies crypto wallet extensions."

"Telegram session hijacking enables self‑propagation."

MITRE ATT&CK
"Initial Access: Phishing via Trusted Contact (T1566)"

"Execution: Malicious Script / PowerShell / Shell (T1059)"

"Credential Access: Telegram Session Hijacking (T1555)"

"Collection: Browser & Wallet Reconnaissance (T1119)"

"Exfiltration: Telegram Bot Channel 'Aurora' (T1041)"

Mitigation
"Verify meeting links and domain authenticity."

"Restrict Telegram session persistence and monitor API tokens."

"Block typosquatted domains and inspect WebRTC traffic."

"Educate employees on fake SDK update lures."

Analyst Notes
"BlueNoroff’s phishing kit shows advanced refinement and self‑propagating design."

"AI‑generated faces and hijacked Telegram accounts increase credibility of lures."

"Focus on Zoom/Teams reflects targeting of crypto and finance professionals."

"Organizations must treat identity and communication channels as critical security assets
