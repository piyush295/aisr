# AISR — AI Autonomous Security Researcher

> **Replaces ethical hackers.** 23 autonomous AI agents. World's most powerful security platform.
> Attack. Defend. Predict. Heal. — All without a human.

## 23 Autonomous AI Agents

| # | Agent | Replaces | Category |
|---|-------|----------|----------|
| 1 | Recon Agent | OSINT analyst | 🔴 RED |
| 2 | Vulnerability Agent | Scanner operator | 🔴 RED |
| 3 | Exploit Validation | PoC developer | 🔴 RED |
| 4 | Exploit Chain | Senior pentester (50-step chains) | 🔴 RED |
| 5 | Zero-Day Discovery | Elite vuln researcher | 🔴 RED |
| 6 | API Security | API pentester | 🔴 RED |
| 7 | Cloud Security | Cloud security architect | 🔴 RED |
| 8 | OT/ICS/SCADA | Industrial security specialist | 🔴 RED |
| 9 | SOC Agent | SOC L1-L3 analysts | 🔵 BLUE |
| 10 | Self-Healing | Incident responder + DevOps | 🔵 BLUE |
| 11 | AI Worm Defense | AI threat hunter | 🔵 BLUE |
| 12 | Deepfake Shield | Social engineering defense | 🔵 BLUE |
| 13 | Red vs Blue Loop | Red team + Blue team exercise | 🔵 BLUE |
| 14 | Threat Intelligence | Threat intel analyst | 🟡 INTEL |
| 15 | Dark Web Intel | Dark web analyst | 🟡 INTEL |
| 16 | Supply Chain | Dependency auditor | 🟡 INTEL |
| 17 | Attack Surface DNA™ | CISO risk assessment | 🟡 INTEL |
| 18 | Breach Simulation | Tabletop exercise facilitator | 🟡 INTEL |
| 19 | DFIR Agent | Forensics investigator | 🟣 FORENSICS |
| 20 | AI Agent Security | Prompt injection tester | 🟠 SPECIAL |
| 21 | MCP Security | AI infrastructure auditor | 🟠 SPECIAL |
| 22 | AI vs AI Combat | AI attack resistance tester | 🟠 SPECIAL |
| 23 | Report Agent | Report writer + compliance auditor | 📋 REPORT |

## Unique Systems (No Competitor Has These)

| System | What It Does |
|--------|-------------|
| **Cognitive Memory** | Cross-session learning — remembers past scans, patterns, improves over time |
| **Red vs Blue Loop** | Attack agent evolves vs defense agent — both get better continuously |
| **AI Worm Defense** | Detects autonomous AI worms, rogue agents, machine-speed attacks |
| **MCP Security** | Secures AI agent infrastructure (2026's biggest gap) |
| **Deepfake Shield** | Real-time deepfake detection + employee simulation training |
| **Self-Healing** | Zero-human auto-remediation: detect → fix → verify → learn |
| **OT/ICS/SCADA** | Industrial control system security (power grids, factories) |

## Quick Start

```bash
cp .env.example .env    # Add GROQ_API_KEY
docker compose up -d     # MongoDB + Neo4j + Redis
cd backend && pip install -r requirements.txt
uvicorn app.main:app --reload

# Full autonomous pentest (replaces ₹5-10 lakh manual engagement)
python cli/main.py full-scan target.com

# Individual agents
python cli/main.py recon target.com
python cli/main.py scan target.com
python cli/main.py zero-day ./app.py python
python cli/main.py exploit-chain target.com --goal rce
python cli/main.py cloud "iam_config" aws
python cli/main.py api-sec https://api.target.com graphql
python cli/main.py mcp-scan https://mcp.target.com
python cli/main.py ot-scan 192.168.1.100 --environment "power_plant"
python cli/main.py combat --rounds 10
python cli/main.py red-blue --iterations 10
python cli/main.py supply-chain "express,lodash,axios" npm
python cli/main.py darkweb target.com
python cli/main.py breach-sim target.com
python cli/main.py heal
python cli/main.py ai-worm
python cli/main.py deepfake-detect "suspicious_content" text
python cli/main.py deepfake-sim "Target Corp"
python cli/main.py agent-sec https://chatbot.target.com
python cli/main.py dna target.com
python cli/main.py agents
```

## AISR vs Competition

| Feature | XBOW | CrowdStrike | Darktrace | Wiz | **AISR** |
|---------|------|-------------|-----------|-----|----------|
| Autonomous pentesting | ✅ | ❌ | ❌ | ❌ | ✅ |
| Zero-day discovery | ❌ | ❌ | ❌ | ❌ | ✅ |
| 50+ step exploit chains | ✅ | ❌ | ❌ | ❌ | ✅ |
| SOC/Defense | ❌ | ✅ | ✅ | ❌ | ✅ |
| DFIR/Forensics | ❌ | ✅ | ❌ | ❌ | ✅ |
| AI Worm Defense | ❌ | ❌ | ❌ | ❌ | ✅ |
| MCP Security | ❌ | ❌ | ❌ | ❌ | ✅ |
| AI Agent Security | ❌ | ❌ | ❌ | ❌ | ✅ |
| OT/ICS/SCADA | ❌ | ❌ | ✅ | ❌ | ✅ |
| Cloud Posture | ❌ | Partial | ❌ | ✅ | ✅ |
| API/GraphQL | ❌ | ❌ | ❌ | ❌ | ✅ |
| Dark Web Intel | ❌ | ✅ | ❌ | ❌ | ✅ |
| Deepfake Defense | ❌ | ❌ | ❌ | ❌ | ✅ |
| Supply Chain Predict | ❌ | ❌ | ❌ | ❌ | ✅ |
| Breach Simulation | ❌ | ❌ | ❌ | ❌ | ✅ |
| Self-Healing | ❌ | ❌ | Partial | ❌ | ✅ |
| Attack Prediction | ❌ | ❌ | Partial | ❌ | ✅ |
| Cross-session Memory | ❌ | ❌ | ❌ | ❌ | ✅ |
| Red vs Blue Loop | ❌ | ❌ | ❌ | ❌ | ✅ |
| Indian Compliance | ❌ | ❌ | ❌ | ❌ | ✅ |

## Tech Stack

- **Backend**: Python 3.12, FastAPI, Motor (async MongoDB)
- **LLM**: Groq API (Llama 3.3 70B)
- **Database**: MongoDB + Neo4j (Knowledge Graph)
- **Memory**: Cognitive Memory System (cross-session learning)
- **CLI**: Typer + Rich
- **Frontend**: Next.js + Tailwind CSS
- **Infra**: Docker Compose
- **Tools**: Subfinder, httpx, Nmap, Nuclei, SQLMap, Nikto, Volatility, YARA

## Architecture

```
User → CLI / Dashboard / API
              ↓
        FastAPI + WebSocket
              ↓
     AI Command Center (Orchestrator)
              ↓
┌─────────────────────────────────────────────────┐
│ 🔴 RED TEAM    │ 🔵 BLUE TEAM   │ 🟡 INTEL     │
│ Recon          │ SOC            │ Threat Intel  │
│ Vuln           │ Self-Healing   │ Dark Web      │
│ Exploit Chain  │ AI Worm Def    │ Supply Chain  │
│ Zero-Day       │ Deepfake Shield│ Attack DNA    │
│ API Security   │ Red/Blue Loop  │ Breach Sim    │
│ Cloud Security │                │               │
│ OT/ICS/SCADA   │ 🟣 FORENSICS   │ 🟠 SPECIAL    │
│                │ DFIR           │ AI Agent Sec  │
│                │                │ MCP Security  │
│                │                │ AI Combat     │
│                │                │ 📋 Report     │
└─────────────────────────────────────────────────┘
              ↓
   MongoDB + Neo4j + Cognitive Memory
              ↓
        Groq LLM (Multi-model)
```

## License

Proprietary — AISR Platform
