<p align="center">
  <img src="./assets/christmas-lights.gif" width="100%" alt="A string of blinking pixel-art Christmas lights" />

<h2 align="center"><strong>I build tools for security monitoring, detection engineering, and AI evaluation</strong></h2>

<p align="center">
  <a href="#detection-engineering"><img src="https://img.shields.io/badge/Detection%20Engineering-0969DA?style=for-the-badge" alt="Jump to Detection Engineering" /></a>
  <a href="#featured-projects"><img src="https://img.shields.io/badge/Application%20Security-0969DA?style=for-the-badge" alt="Jump to Application Security" /></a>
  <a href="#about"><img src="https://img.shields.io/badge/AI%20Evaluation-0969DA?style=for-the-badge" alt="Jump to AI Evaluation" /></a>
</p>

<p align="center">
  <a href="#toolbox">Toolbox</a> · <a href="#featured-projects">Featured Projects</a> · <a href="#connect">Connect</a>
</p>

## About

Trying to learn more about Cybersecurity and Software Security. My projects look at how to spot suspicious activity and make the results easier to investigate. I also evaluate AI-generated code and reasoning by comparing the model’s claims with the test output and the code changes, helping create safer more secure AI generated projects.

## Toolbox
**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=py,powershell,js,ts,php,java,bash" alt="Python, PowerShell, JavaScript, TypeScript, PHP, Java, Bash" />
</p>

**Frameworks & Libraries**
<p>
  <img src="https://skillicons.dev/icons?i=react,fastapi,tauri" alt="React, FastAPI, Tauri" />
</p>

**Cloud & DevOps**
<p>
  <img src="https://skillicons.dev/icons?i=aws,azure,docker,githubactions" alt="AWS, Azure, Docker, GitHub Actions" />
</p>

**Systems**
<p>
  <img src="https://skillicons.dev/icons?i=windows,linux" alt="Windows, Linux" />
</p>

**Tools**
<p>
  <img src="https://skillicons.dev/icons?i=git,github,postman,nodejs,npm,notion,obsidian" alt="Git, GitHub, Postman, Node.js, npm, Notion, Obsidian" />
</p>

**Security**
<p>
  <img src="https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk" />
  <img src="https://img.shields.io/badge/Sysmon-0078D4?style=for-the-badge" alt="Sysmon" />
  <img src="https://img.shields.io/badge/Wazuh-1E40AF?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Snort-B91C1C?style=for-the-badge" alt="Snort" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Semgrep-0E7490?style=for-the-badge&logo=semgrep&logoColor=white" alt="Semgrep" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-7F1D1D?style=for-the-badge" alt="MITRE ATT&CK" />
</p>

## Featured Projects
| Project | What it is | Stack |
|---|---|---|
| [Artex Detection Lab](https://github.com/MatthewJunkins445/artex-detection-lab)<br><sub>Detection engineering</sub> | Uses ArtexPot session logs to trigger a real-time Splunk alert when code runs on a decoy. | Splunk + Docker + Bash |
| [Workflow Injection Guard](https://github.com/MatthewJunkins445/workflow-injection-guard)<br><sub>Application security</sub> | Flags risky GitHub Actions patterns on the lines a pull request changes, using custom Semgrep rules with test fixtures and end-to-end checks. | GitHub Actions + Semgrep + Python |
| [L.O.G.S.](https://github.com/MatthewJunkins445/L.O.G.S.)<br><sub>Network monitoring</sub> | A desktop dashboard that shows network exposure, firewall findings, and live traffic alerts in one place. | React + Tauri + FastAPI + Python |
| [MCP Gateway](https://github.com/MatthewJunkins445/mcp-gateway)<br><sub>AI security</sub> | A local proxy between an AI agent and its MCP servers that only exposes approved tools whose definitions match a lock file. | Python + MCP SDK |

## Detection Engineering

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/matrix-dark.svg">
  <img src="./assets/matrix-light.svg" width="793" alt="My detections on the MITRE ATT&CK matrix: T1059 and T1059.001, PowerShell and code execution on a decoy; T1110, SSH brute force; and, in progress, T1046 service sweep and T1552 decoy secret access, highlighted on a miniature matrix.">
</picture>

| Detection | Data source | ATT&CK |
|---|---|---|
| Suspicious PowerShell execution | Sysmon → Splunk | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) |
| SSH brute-force attempts | SSH auth logs → Splunk | [T1110](https://attack.mitre.org/techniques/T1110/) |
| Code execution on a decoy service | [ArtexPot](https://github.com/MatthewJunkins445/artex-detection-lab) session logs → Splunk | [T1059](https://attack.mitre.org/techniques/T1059/) |
| Rapid multi-service sweep from one source *(in progress)* | [ArtexPot](https://github.com/MatthewJunkins445/artex-detection-lab) session logs → Splunk | [T1046](https://attack.mitre.org/techniques/T1046/) |
| Credential and secret access on decoys *(in progress)* | [ArtexPot](https://github.com/MatthewJunkins445/artex-detection-lab) session logs → Splunk | [T1552](https://attack.mitre.org/techniques/T1552/) |
| Network anomaly alerts | Live traffic → [L.O.G.S.](https://github.com/MatthewJunkins445/L.O.G.S.) | — |

## Commit History
<!--
  Regenerated daily by .github/workflows/profile-3d.yml.
  .github/scripts/profile_3d.py draws this year across the middle (resets on January 1),
  this month zoomed in at the bottom left (resets on the 1st), and the radar chart top-right.
  Colors live in .github/profile-3d-settings.json (grey -> GitHub blue, with a dark-mode palette).
  The languages chart is built by .github/scripts/languages.py in the same workflow.
-->
<p align="center">
  <img src="./profile-3d-contrib/profile-3d.svg" width="900" alt="Isometric 3D graphs of my GitHub contributions this year and this month, with a radar chart of commits, issues, pull requests, reviews and repos" />
</p>

<p align="center">
  <img src="./profile-3d-contrib/languages.svg" width="793" alt="" />
</p>
