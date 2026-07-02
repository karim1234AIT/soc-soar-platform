<div align="center">

# 🛡️ SOC-SOAR Platform

**Détection et réponse automatisée aux cybermenaces, propulsée par l'IA**

![Status](https://img.shields.io/badge/status-PFE%20défendu-success)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14-red)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

*Projet de Fin d'Études — Master 1 Ingénierie Réseaux & Sécurité Informatique*
*ENIAD — Université Mohamed Premier, Oujda*

</div>

---

## 🎯 Le problème

Dans un SOC traditionnel, un analyste met en moyenne **15 à 30 minutes** pour traiter une alerte : vérifier la source, enrichir le contexte, décider d'une action, l'exécuter. Pendant ce temps, l'attaquant progresse.

## ✅ La solution

Une chaîne de détection-réponse **100 % automatisée**, de l'alerte Wazuh à l'action de remédiation, avec une couche IA qui filtre les faux positifs avant toute action automatique.

<div align="center">

**Résultat : réduction du MTTR de ~95 à 97 % sur les 3 scénarios testés**

</div>

---

## ⚙️ Comment ça marche

```text
Alerte Wazuh → Classification → Enrichissement (VT + OTX) → Scoring → 
Vérification IA (faux positif ?) → Action automatique OU escalade analyste
```

| # | Scénario | Déclencheur | Action |
|---|---|---|---|
| 1 | 🔓 Brute-force SSH | Règles Wazuh 5710-5716 | Blocage IP automatique (`netsh.exe`) |
| 2 | 🦠 Malware / FIM | Hash détecté malveillant | Mise en quarantaine (`quarantine.ps1`) |
| 3 | 👤 Activité suspecte | Création compte, PowerShell suspect... | Analyse IA de la chaîne d'attaque → validation humaine |

---

## 🧠 L'intelligence artificielle au cœur du système

Deux agents IA (Groq / Llama 3.3 70B) tournent en parallèle du moteur de scoring classique :

- **AI_FP_Check** — avant chaque action automatique, l'IA évalue si l'alerte est un faux positif. Principe *fail-closed* : en cas de doute, on bloque l'automatisation et on passe la main à l'humain.
- **AI_Chain_Analysis** — pour les cas ambigus, l'IA reconstruit la chronologie des 10 derniers événements de l'agent et identifie un éventuel pattern d'attaque (MITRE ATT&CK).

---

## 🏗️ Stack

| Brique | Outil |
|---|---|
| SIEM / XDR | Wazuh 4.14.4 |
| Orchestration SOAR | Shuffle (Docker Swarm) |
| Gestion de cas | TheHive 5 |
| Threat Intel | VirusTotal + AlienVault OTX |
| IA | Groq — Llama 3.3 70B |
| Scoring | API Python maison (inspirée NIST SP 800-61) |
| Dashboard analyste | Flask + SQLite |

Déployé sur 5 VMs, réseau isolé host-only (`192.168.56.0/24`).

---

## 📁 Structure

```
soc-soar-platform/
├── docs/           → captures d'écran & schémas
├── shuffle/        → export du pipeline (secrets retirés)
├── scripts/        → score_api.py, events_api.py, modules IA
├── active-response/→ scripts de remédiation Windows
└── .env.example    → template de configuration
```

---

## 🚀 Installation rapide

```bash
git clone https://github.com/karim1234AIT/soc-soar-platform.git
cd soc-soar-platform
cp .env.example .env   # puis renseigne tes propres clés API
```

Déploie Wazuh, Shuffle et TheHive selon leurs docs respectives, importe `shuffle/pipeline.json`, lance les APIs :

```bash
python3 scripts/score_api.py
python3 scripts/events_api.py
```

---

## 📸 Aperçu

<div align="center">
<img src="docs/FULL_ARCHET_VMS.png" width="45%"/>
<img src="docs/wazuh_dash.png" width="45%"/>
</div>

*Plus de captures dans le dossier [`docs/`](docs/)*

---

## 👥 Équipe

**AIT MBAREK Karim** · **IDCHAOUDI Youssef** · **TAHRI Mohammed**

Encadré par **Prof. Manale Boughanja** — Soutenu le 1er juillet 2026

---

## 📄 License

MIT — voir [LICENSE](LICENSE)
