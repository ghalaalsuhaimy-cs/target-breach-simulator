# 🎯 From Breach to Boardroom
### An interactive simulation of the 2013 Target data breach

🔴 **Live demo:** https://ghalaalsuhaimy-cs.github.io/target-breach-simulator/

An interactive, narrated story of one of the biggest retail data breaches in history. You follow the attack through the attacker's eyes, then sit in Target's boardroom and decide which security control to fund first.

## 🎬 What happens
1. **Recon:** the attacker targets a small HVAC vendor (Fazio Mechanical)
2. **Delivery:** a phishing email steals the vendor's portal password
3. **Exploit:** login to Target's vendor portal, with no MFA
4. **Install:** BlackPOS malware on the point-of-sale terminals
5. **Missed alerts:** FireEye warnings on 30 Nov and 2 Dec 2013 were not acted on
6. **Exfiltration:** about 11 GB of data sent out via the U.S. and Brazil to Russia
7. **Boardroom:** the audience picks one of three controls and sees how it would have stopped the attack

## ✨ Features
- English voice narration with Arabic subtitles
- Cinematic camera zoom and focus transitions
- Sound effects generated in the browser with the Web Audio API (no audio files)
- Interactive "what if" ending based on the audience's choice
- Kill chain tracker, based on the U.S. Senate "kill chain" report

## 🛠️ Built with
HTML · CSS · JavaScript · SVG · Web Audio API · Web Speech API

A single file with no libraries and no frameworks.

## ⌨️ Controls
| Key | Action |
|-----|--------|
| Click / Space | Start |
| 1 / 2 / 3 | Choose a control |
| Enter | Continue after the summary |
| R | Choose again |

## 📚 Sources
- U.S. Senate Committee on Commerce, Science, and Transportation (2014). *A "Kill Chain" Analysis of the 2013 Target Data Breach*
- Target Corporation press releases (2014, 2015)
- Office of the Attorney General of Connecticut (2017)
- Krebs, B. (2014). *Target Hackers Broke in Via HVAC Company*

## 👩‍💻 Author
**Ghala Alsuhaymi**, Computer Science student
Group 9 · Fundamentals of Cybersecurity · Fall 2026
