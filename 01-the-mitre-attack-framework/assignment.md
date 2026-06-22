---
slug: the-mitre-attack-framework
id: eybjapebqvn2
type: challenge
title: 'Module 1: The MITRE ATT&CK Framework'
teaser: The industry-standard language for describing how attackers operate — and
  the foundation for everything Illumio Insights surfaces.
notes:
- type: text
  contents: |-
    # Module 1: The MITRE ATT&CK Framework

    Before you can investigate an incident or respond to an alert, you need a shared language for describing what attackers do. MITRE ATT&CK is that language — and it is the one Illumio Insights uses to label every threat it detects.

    This module introduces the framework from the ground up: what it is, how it is structured, and how the Illumio Insights console surfaces its classifications directly in your investigation workflow.

    **The single takeaway: Every ATT&CK Tactic you learn translates directly into faster, more confident incident response when Insights surfaces it in an alert.**

    Estimated time: 20–25 minutes
tabs:
- id: 7xn8zazgc0mb
  title: Knowledge Assessment
  type: service
  hostname: bookworm
  port: 8080
difficulty: ""
timelimit: 2700
lab_config:
  default_layout: AssignmentLeft
  default_layout_sidebar_size: 50
enhanced_loading: null
---

In this module you will explore the structure of the **MITRE ATT&CK Framework** — the open-source knowledge base that documents how real-world attackers operate. By the end you will understand how the framework is organised and how Illumio Insights uses its language to describe threats in your environment.

> [!NOTE]
> **Estimated time:** 20–25 minutes. This module is foundational — every concept introduced here is used again in Modules 2 through 5.

---

# Task 1: What the MITRE ATT&CK Framework Is
==========

## Task 1.1 – The Knowledge Base

**1 )** **MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge) is a free, continuously updated knowledge base maintained by the MITRE Corporation. It documents how real threat actors operate — drawn from publicly reported incidents, malware analysis, and incident response investigations worldwide.

It is the closest thing the security industry has to a universal language for describing attacks. Security teams, vendors, regulators, and IR firms all speak it.

**2 )** The framework answers three questions about any observed attack behaviour:

| Concept | The question it answers | Example |
|---|---|---|
| **Tactic** | What is the attacker trying to achieve? | Move laterally through the network |
| **Technique** | How are they achieving it? | Use Remote Desktop Protocol (RDP) |
| **Procedure** | What exactly are they doing, step by step? | Log in via RDP with stolen credentials, copying tools from host A to host B |

> [!TIP]
> A useful mental model: a **Tactic** is the goal, a **Technique** is the method, and a **Procedure** is the specific execution. The same Tactic can be achieved by many different Techniques; the same Technique can be carried out in many different Procedures.

**3 )** The framework is used by:

- **SOC analysts** — to classify and investigate alerts
- **Threat hunters** — to proactively search for attacker behaviour patterns
- **Incident responders** — to reconstruct what an attacker did and in what sequence
- **Security engineers** — to identify gaps in detection and control coverage
- **Security vendors** — to label detections consistently so customers can correlate across tools

---

## Task 1.2 – The 14 Enterprise Tactics

**1 )** Open your browser and navigate to the MITRE ATT&CK Enterprise Tactics page:

https://attack.mitre.org/tactics/enterprise/

**2 )** The Enterprise matrix documents **14 Tactics**. They are not numbered sequentially — the framework has evolved over time and new Tactics have been added without renumbering. Read each Tactic ID and name carefully:

| Tactic ID | Tactic Name | What the attacker is doing |
|---|---|---|
| TA0043 | Reconnaissance | Gathering information before the attack begins |
| TA0042 | Resource Development | Building or acquiring tools and infrastructure |
| TA0001 | Initial Access | Getting their first foothold in the target environment |
| TA0002 | Execution | Running malicious code |
| TA0003 | Persistence | Maintaining access after reboots or interruptions |
| TA0004 | Privilege Escalation | Obtaining higher permissions |
| TA0005 | Defense Evasion | Avoiding detection by security tools |
| TA0006 | Credential Access | Stealing passwords and credentials |
| TA0007 | Discovery | Learning about the environment they are now inside |
| TA0008 | Lateral Movement | Moving from host to host within the network |
| TA0009 | Collection | Gathering data to be exfiltrated |
| TA0010 | Exfiltration | Sending data out of the environment |
| TA0011 | Command and Control | Maintaining communication with the compromised environment |
| TA0040 | Impact | Destroying, encrypting, or disrupting the target |

> [!NOTE]
> Select any Tactic ID on the MITRE website to see the full list of Techniques documented under it. Each Tactic typically has between 3 and 17 Techniques, with many Techniques having additional Sub-Techniques beneath them.

**3 )** The 14 Tactics map roughly to the **attack lifecycle** — from the earliest pre-attack activities through to the final impact on the victim. An attacker does not always use every Tactic: they pick the path of least resistance to their objective.

> [!IMPORTANT]
> The Tactics that cause the most damage — and where Illumio Insights adds the most detection value — are in the **middle and later stages**: Lateral Movement (TA0008), Exfiltration (TA0010), and Command and Control (TA0011). You will study these in depth in Modules 2 and 3.

---

## Task 1.3 – Techniques and Sub-Techniques

**1 )** Navigate to the MITRE ATT&CK Enterprise Techniques page:

https://attack.mitre.org/techniques/enterprise/

**2 )** Techniques are the core of the framework. Each Technique describes a specific method an attacker uses to achieve a Tactic. As of 2025, the Enterprise matrix documents over **200 Techniques**.

**3 )** Many Techniques have **Sub-Techniques** — more specific variations of the same method. Sub-Techniques use a decimal suffix. For example:

- **T1021** — Remote Services *(the parent Technique)*
  - **T1021.001** — Remote Desktop Protocol (RDP)
  - **T1021.002** — SMB/Windows Admin Shares
  - **T1021.006** — Windows Remote Management (WinRM)

> [!TIP]
> Sub-Techniques matter for detection. Identifying which sub-technique is in use tells you exactly which port and protocol to target. T1021.001 means close RDP (port 3389). T1021.002 means close SMB (port 445). The parent Technique alone is too broad to act on directly.

**4 )** Select **T1021 – Remote Services** on the techniques page and review the full list of Sub-Techniques. Notice that each sub-technique links to:

- **Procedure Examples** — real documented cases from known threat actors
- **Mitigations** — controls that reduce the risk of this Technique being used successfully
- **Detection Strategies** — how to spot this Technique in your environment

---

## Task 1.4 – The Threat Actor Categories

**1 )** Attackers come from many different backgrounds. Understanding who is likely to target your organisation shapes which Tactics and Techniques you should prioritise:

| Threat Actor | Typical Motivation | Most Likely Tactics |
|---|---|---|
| Nation-state groups | Espionage, sabotage | Persistence, Lateral Movement, Exfiltration |
| Criminal gangs | Financial gain, ransomware | Initial Access, Lateral Movement, Impact |
| Hacktivists | Political or ideological goals | Initial Access, Impact, Defacement |
| Insider threats | Grievance, financial gain | Collection, Exfiltration |
| Lone attackers | Financial gain, notoriety | Initial Access, Credential Access |

**2 )** Risk profiles vary significantly by industry. A financial services organisation faces different priorities than a hospital or a power company — but Lateral Movement (TA0008) appears in the attack path of nearly every major incident regardless of sector. It is the universal chokepoint.

---

# Task 2: How Illumio Insights Uses the ATT&CK Language
==========

## Task 2.1 – Introduction to Illumio Insights

**1 )** In your **Illumio Console**, navigate to:

**Insights → Insights Agent Findings**

This is the primary investigation hub in Illumio Insights. It surfaces AI-generated investigative reports based on your environment's network behaviour, mapped directly to ATT&CK Tactics and Techniques. Wherever you see a Tactic label — for example, **TA0008** or **TA0010** — that is a direct reference to the MITRE ATT&CK Tactic you are studying in this course.

**2 )** Insights organises its views around **personas** — pre-configured lenses that filter findings based on your security role. The same underlying data is always present; the persona controls which views are surfaced and how findings are prioritised.

To select a persona, open the **Properties to View** dropdown at the top of the Insights Agent Findings page. Select one or more personas from the list and click **Done**. You can select **multiple personas simultaneously** — useful when an investigation spans IR and threat hunting responsibilities.

The available personas and the roles they are designed for:

| Persona | Typical Roles |
|---|---|
| **All Insights** *(default)* | Cloud security architect, security engineer, DevSecOps engineer, threat detection engineer |
| **Threat Hunting** | SOC analyst, threat detection engineer, threat hunter |
| **Incident Response** | Cloud security engineer |
| **Malware Defense** | Vulnerability management engineer, security risk analyst |
| **Compliance Monitoring** | GRC analyst, cloud compliance analyst, cybersecurity risk analyst |
| **Data Security** | Security risk analyst |
| **Executive Dashboard** | CISO, VPs and other executives |
| **IT Manager** | IT manager |

**3 )** Illumio Insights automatically maps the network behaviour it observes to ATT&CK Tactics and surfaces them in:

- **Insights Agent Findings** — investigation summaries scoped to the selected persona
- The **Findings** section of each investigation — each threat is labelled with its ATT&CK Tactic ID
- **Recommended Actions** — each action references the Tactic it addresses

> [!NOTE]
> You do not need to manually identify which Tactic is occurring. Insights does the classification. Your role is to understand what each Tactic means so you can judge severity, prioritise response, and decide what action to take. That is the value of learning this framework.

---

## Task 2.2 – The Insights Console: Menu Overview and Personas

**1 )** The **Insights** section of the Illumio console contains nine views, each surfacing a different category of security data from your environment. You will use these views throughout this course. Here is what each one is:

| Menu Item | What it surfaces |
|---|---|
| **Insights Agent Findings** | AI-generated investigative reports scoped to a persona — your primary investigation workflow |
| **Insights Hub** | A consolidated summary dashboard drawing signals from across all other Insights views |
| **External Data Transfer** | Workloads sending unusually large volumes of data outside your environment |
| **Known Public LLMs** | Traffic to publicly accessible AI services (ChatGPT, Claude, Gemini, etc.) — a data exfiltration risk vector |
| **Label Insights** | Your workload inventory organised by label — role, environment, and application classifications |
| **Country Insights** | Geographic distribution of external traffic from your environment |
| **Firewall Insights** | Blocked and allowed traffic at the policy layer — what your rules are doing and where the gaps are |
| **Risky Services Traffic** | Network flows using protocols associated with lateral movement — RDP, SMB, WinRM, SSH |
| **Malicious IP Traffic** | Flows from your workloads to IP addresses matched against threat intelligence feeds |

> [!NOTE]
> This course covers all nine views. The table in step 3 below maps where each is explored in depth. For now, focus on understanding what each view is — the context for *why* each matters builds as you work through the modules.

---

**2 )** The **Threat Hunting** persona is the deepest investigative tool in Insights and the one this course focuses on throughout. It is designed for analysts who need to move from an initial signal to a structured, evidence-based picture of what is happening in the environment.

To launch a Threat Hunter investigation:

1. Navigate to **Insights → Insights Agent Findings**
2. Select **Threat Hunter** from the **Properties to View** dropdown and click **Done**
3. Select one of the findings to open the **Investigation Analysis** pane
4. From here you can click the **+** icon to select a time frame and launch a new investigation — you will do this in full in Module 5

> [!NOTE]
> You will use this workflow in full detail in **Module 5: Incident Response with Illumio Insights**. The steps here are an orientation — you do not need to complete a full investigation now.

The analysis takes a few minutes. When complete, the report contains four structured sections:

| Section | What it contains |
|---|---|
| **Overview** | An attention level rating (Critical, High, Medium, or Low) and a summary of the findings |
| **Findings** | Detailed descriptions of discovered threats, the ATT&CK Tactic(s) in use, and the number of workloads impacted |
| **Workloads in Flow** | A visual map of traffic flows associated with each threat, with options to drill into individual workloads and quarantine compromised resources |
| **Recommended Actions** | Prioritised response steps targeted at specific teams: SOC, Incident Response, Network Security, Cloud Engineering, IAM, and Application/Database owners |

> [!IMPORTANT]
> The Findings section labels each discovered threat with its **ATT&CK Tactic ID** — for example, TA0008 (Lateral Movement) or TA0011 (Command and Control). This is the direct bridge between the framework you are learning and the live alert you are responding to. Every Tactic you study in Modules 1–4 is a label you will recognise when it appears in a Threat Hunter Findings report.

---

**3 )** Two features inside the Threat Hunter persona let you refine how investigations develop over time:

**Comments** — You can add comments to any Finding. Insights Agent classifies each automatically:

- **Instructional comment** — Contains actionable guidance (e.g., *"This is a false positive; ignore going forward"* or *"Prioritise region X"*). Incorporated into the next investigation, adjusting its focus accordingly.
- **Collaborative comment** — A note for your team (e.g., *"Please review this later"*). Preserved for team communication but does not influence future analyses.

**Tags** — Each investigation can be tagged with an analyst verdict (True Positive, False Positive, Benign Positive, Undetermined) and with MITRE Tactic classifications. Insights Agent may assign MITRE Tactic tags automatically based on what it detects. Tagged investigations are searchable and filterable in the Agent Findings view.

> [!TIP]
> Use Instructional comments to train the investigation to your environment. A single comment telling the agent to ignore a known-good administrative flow eliminates that false positive from every subsequent investigation — the persona adapts over time.

---

**4 )** The nine Insights menu items are covered in depth across this course at the points where they are most relevant to the ATT&CK concepts being studied:

| Menu Item | Covered in depth | ATT&CK connection |
|---|---|---|
| Risky Services Traffic | Module 2 | Lateral Movement (TA0008) — T1021 RDP/SMB/WinRM |
| Label Insights | Module 2 | Workload classification — understanding what is risky and why |
| Malicious IP Traffic | Module 3 | Command and Control (TA0011) |
| External Data Transfer | Module 3 | Exfiltration (TA0010) |
| Firewall Insights | Module 3 | Policy-layer detection for C2 and exfiltration |
| Country Insights | Module 3 (introduced) / Module 4 (nation-state APT context) | C2 geography + APT attribution |
| Insights Agent Findings | Module 5 | Full IR investigation workflow |
| Insights Hub | Module 5 | IR summary dashboard |
| Known Public LLMs | Module 6 Optional | Data security — shadow AI as an exfiltration risk |

---

**✅ Module 1 Complete**

You now understand the structure of the MITRE ATT&CK framework, how Illumio Insights uses its language, and how the nine Insights views and personas let you investigate threats from the perspective of your specific security role. In Module 2 you will research the first half of the attack kill chain — from Initial Access through to Lateral Movement — using the ATT&CK website.

Proceed to **Module 2: The Attack Path — Initial Access to Lateral Movement**.
