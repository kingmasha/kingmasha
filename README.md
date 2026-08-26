<svg viewBox="0 0 860 150" xmlns="http://www.w3.org/2000/svg" role="img"
     aria-label="Offensive Security x Applied AI">
  <defs>
    <!-- rounded panel clip so the scan glow never spills past the corners -->
    <clipPath id="panel">
      <rect x="1" y="1" width="858" height="148" rx="16" ry="16"/>
    </clipPath>

    <!-- horizontal falloff for the moving scan glow -->
    <linearGradient id="scanGlow" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0"    stop-color="#5EEAD4" stop-opacity="0"/>
      <stop offset="0.5"  stop-color="#5EEAD4" stop-opacity="0.28"/>
      <stop offset="0.82" stop-color="#5EEAD4" stop-opacity="0.55"/>
      <stop offset="1"    stop-color="#5EEAD4" stop-opacity="0"/>
    </linearGradient>

    <!-- faint vertical vignette on the panel -->
    <linearGradient id="bg" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#0F1621"/>
      <stop offset="1" stop-color="#0B0F16"/>
    </linearGradient>
  </defs>

  <g clip-path="url(#panel)">
    <!-- base panel -->
    <rect x="0" y="0" width="860" height="150" fill="url(#bg)"/>

    <!-- subtle CRT scanlines -->
    <g fill="#5EEAD4" opacity="0.035">
      <rect x="0" y="14"  width="860" height="1"/>
      <rect x="0" y="34"  width="860" height="1"/>
      <rect x="0" y="54"  width="860" height="1"/>
      <rect x="0" y="74"  width="860" height="1"/>
      <rect x="0" y="94"  width="860" height="1"/>
      <rect x="0" y="114" width="860" height="1"/>
      <rect x="0" y="134" width="860" height="1"/>
    </g>

    <!-- title block -->
    <text x="40" y="70" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
          font-size="30" font-weight="700" letter-spacing="1.5" fill="#E6FBF6">OFFENSIVE
      <tspan fill="#5EEAD4"> SECURITY</tspan>
    </text>
    <text x="40" y="104" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
          font-size="30" font-weight="700" letter-spacing="1.5" fill="#E6FBF6">&#215;
      <tspan fill="#5EEAD4"> APPLIED&#160;AI</tspan>
    </text>
    <text x="42" y="128" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
          font-size="12.5" letter-spacing="3" fill="#6B7F7B">PENTESTER &#183; IT DEVELOPER &#183; AI ENGINEER</text>

    <!-- corner status: blinking dot + label -->
    <g font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace">
      <circle cx="726" cy="30" r="4" fill="#D4AF37">
        <animate attributeName="opacity" values="1;0.15;1" dur="1.4s" repeatCount="indefinite"/>
      </circle>
      <text x="740" y="34" font-size="12" letter-spacing="2" fill="#D4AF37">LIVE&#160;SCAN</text>
    </g>

    <!-- top / bottom rails -->
    <rect x="20" y="8"   width="820" height="1.5" fill="#134E4A"/>
    <rect x="20" y="141" width="820" height="1.5" fill="#134E4A"/>

    <!-- ── the scanner line: sweeps left to right, forever ── -->
    <g>
      <!-- wide soft glow -->
      <rect x="-30" y="2" width="60" height="146" fill="url(#scanGlow)"/>
      <!-- bright core line -->
      <rect x="-1"  y="2" width="2"  height="146" fill="#8FF7E7" opacity="0.9"/>
      <!-- leading edge accent -->
      <rect x="1"   y="2" width="1"  height="146" fill="#D4AF37" opacity="0.6"/>

      <animateTransform attributeName="transform" type="translate"
                        values="-40 0; 900 0; 900 0"
                        keyTimes="0; 0.82; 1"
                        dur="3.6s" repeatCount="indefinite" calcMode="linear"/>
    </g>

    <!-- panel border on top of everything -->
    <rect x="1" y="1" width="858" height="148" rx="16" ry="16"
          fill="none" stroke="#1C3A38" stroke-width="1.5"/>
  </g>
</svg>

<div align="center">

# `Offensive Security` × `Applied AI`

**Pentester · IT Developer · AI Engineer** — building the bridge between the two.

![Focus](https://img.shields.io/badge/focus-red_team_%2B_detection_engineering-0F766E?style=flat-square&labelColor=0D1117)
![AI](https://img.shields.io/badge/also-AI_%2F_ML_engineering-0F766E?style=flat-square&labelColor=0D1117)
![Status](https://img.shields.io/badge/status-open_to_work-14B8A6?style=flat-square&labelColor=0D1117)
![Lab](https://img.shields.io/badge/home_lab-always_running-D4AF37?style=flat-square&labelColor=0D1117)

</div>

---

```console
$ cat ./operating_principles.txt
```

> **Pre-2025 repos are practice reps.**
> **2026 onward is production gold — and 90% of it lives in private repos.**
> What's public here is the deliberate **10%**, curated for portfolio visibility.
> You're looking at the tip of the iceberg.

<sub>🌱 Currently deep in: AI engineering · machine-learning models · offensive security · detection engineering.</sub>

---

## <kbd>&nbsp;// ARSENAL&nbsp;</kbd>

```yaml
offensive     : Kali · Metasploit · Burp Suite · Nmap · Wireshark · Recon
                Exploitation · Privilege Escalation · Lateral Movement · Endpoint
blue_team     : SIEM · CDR · Detection Engineering · Log Analysis · Threat Modeling (STRIDE)
frameworks    : OWASP Top 10 · MITRE ATT&CK · PTES · Cyber Kill Chain · Vuln Assessment
ai_ml         : Python · LLM APIs · Pandas · scikit-learn · Prompt Engineering · ML Models
automation    : Web Scraping · ETL Pipelines · REST APIs · Cron / Bash
networking    : TCP/IP · Packet Tracer · Subnetting · IoT · Operating Systems
```

<sub>

![Kali](https://img.shields.io/badge/Kali-0F766E?style=flat-square&logo=kalilinux&logoColor=5EEAD4&labelColor=0D1117)
![Metasploit](https://img.shields.io/badge/Metasploit-0F766E?style=flat-square&logo=metasploit&logoColor=5EEAD4&labelColor=0D1117)
![Burp](https://img.shields.io/badge/Burp_Suite-0F766E?style=flat-square&logo=burpsuite&logoColor=5EEAD4&labelColor=0D1117)
![Wireshark](https://img.shields.io/badge/Wireshark-0F766E?style=flat-square&logo=wireshark&logoColor=5EEAD4&labelColor=0D1117)
![Python](https://img.shields.io/badge/Python-0F766E?style=flat-square&logo=python&logoColor=5EEAD4&labelColor=0D1117)
![Pandas](https://img.shields.io/badge/Pandas-0F766E?style=flat-square&logo=pandas&logoColor=5EEAD4&labelColor=0D1117)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0F766E?style=flat-square&logo=scikitlearn&logoColor=5EEAD4&labelColor=0D1117)
![Linux](https://img.shields.io/badge/Linux-0F766E?style=flat-square&logo=linux&logoColor=5EEAD4&labelColor=0D1117)
![Bash](https://img.shields.io/badge/Bash-0F766E?style=flat-square&logo=gnubash&logoColor=5EEAD4&labelColor=0D1117)

</sub>

---

## <kbd>&nbsp;// CERTIFICATIONS&nbsp;</kbd>

```diff
  EARNED
+ [✔] Cisco — Ethical Hacker
+ [✔] Cisco — Introduction to Cybersecurity
+ [✔] Cisco — Junior Cybersecurity Analyst
+ [✔] Cisco — CEH coursework · Packet Tracer
+ [✔] ISC2 — Candidate (CC track)

  IN PROGRESS / ROADMAP
! [~] CompTIA PenTest+
! [~] CompTIA Security+
! [~] CompTIA CySA+
! [~] OSCP  ── on the way
```

---

## <kbd>&nbsp;// FLAGSHIP BUILD — Home-Lab SIEM & CDR Studio&nbsp;</kbd>

Built a full **SIEM + CDR** environment **from scratch** — not a tutorial deploy, an operate-it-end-to-end setup. I run **live attacks against myself across the bridge** and watch detection + response fire in real time, then tune. The whole loop is **monitored by Jessi**, my self-hosted voice-AI ops assistant.

```text
 [ attacker (me) ] --exploit--> [ target VMs ] --telemetry--> [ SIEM ]
                                                                 |
                                                              detections
                                                                 v
        [ Jessi · AI ops ] <---- real-time alerts ---- [ CDR / response ]
```

`Detection Engineering` · `Log Analysis` · `Blue Team` · `Red vs Blue` · `SIEM Tuning`

<details>
<summary><b>▸ more from the lab</b></summary>

- **Jessi** — self-hosted voice AI assistant; monitors the entire stack with **zero cloud dependency** `Python · LLM · Voice · REST · RSS`
- **Ethical-Hacking Automation Toolkit** — custom recon/enum/reporting scripts that standardise findings output `Python · Kali`
- **Anomaly-Detection Engine** — scrapes & normalises data at scale, flags statistical outliers `Python · Pandas · ETL`
- **This profile's animated dashboard** — pure SVG/SMIL, live GitHub GraphQL data, 23 unit tests, daily Actions cron, hardened with STRIDE `SVG · SMIL · GraphQL · CI`

</details>

---

## <kbd>&nbsp;// CURRENTLY&nbsp;</kbd>

🎓 **BSc, Information Technology** — *in progress* &nbsp;·&nbsp; focus on **Cybersecurity + AI / Machine Learning**
<sub>Core coursework: Modern AI · Data Science · ML models · Databases · Networking · IoT & Digital Transformation</sub>

---

<div align="center">

`Automation-first` &nbsp;·&nbsp; `Self-directed` &nbsp;·&nbsp; `I document like a client is reading it`

[![LinkedIn](https://img.shields.io/badge/Let's_connect_on_LinkedIn-0F766E?style=for-the-badge&logo=linkedin&logoColor=5EEAD4&labelColor=0D1117)](https://linkedin.com/in/daleontask)

</div>
