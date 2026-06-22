---
slug: incident-response-with-illumio-insights
id: bqbujsbrzrgq
type: challenge
title: 'Module 5: Incident Response with Illumio Insights'
teaser: Framework knowledge meets operational practice — running a formal IR investigation,
  mapping findings to ATT&CK, and taking containment action.
notes:
- type: text
  contents: |-
    # Module 5: Incident Response with Illumio Insights

    Modules 1–4 built the framework knowledge. This module is where it becomes operational.

    You will run a formal IR investigation using the Illumio Insights Agent, map what you find to ATT&CK Tactics, document your analyst verdict, and take containment action against a compromised workload.

    Every concept from the previous modules converges here: the 14 Tactics, the Lateral Movement techniques, the APT group profiles, the Insights views. This is the hands-on culmination of the core course.

    **The single takeaway: Insights translates network behaviour into ATT&CK language and gives you the tools to act on it — from detection through to quarantine — in a single workflow.**

    Estimated time: 20–25 minutes
tabs:
- id: gnnrqyaqg8xy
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

In this module you will use the **Illumio Insights Agent** to investigate suspicious activity in your environment, interpret findings through the ATT&CK framework, record your analyst verdict, and quarantine a workload.

> [!NOTE]
> **Estimated time:** 20–25 minutes. This module uses your Illumio Insights console directly. The specific findings you see will reflect your own environment's traffic — they will differ from the examples shown.

---

# Task 1: Launching and Reading an Investigation
==========

## Task 1.1 – Insights Hub

**1 )** Before launching a formal investigation, start with the high-level picture. In your **Illumio Console**, navigate to:

**Insights → Insights Hub**

**2 )** The **Insights Hub** is a consolidated dashboard that adapts its content to the persona you have selected. It surfaces the signals most relevant to your role in a single view, so you can assess the current state of your environment before drilling into any individual Insights area.

**3 )** With the **Threat Hunting** persona active, the Hub displays the following:

| Section | What it shows |
|---|---|
| **Most Recent Investigation Analysis** | The latest Threat Hunter investigation summary — attention level, Tactics identified, and a snapshot of findings |
| **Top 10 Malicious IPs** | The highest-volume malicious IP connections currently active in your environment |
| **Top Source Workloads with External Data Transfer** | The workloads generating the largest outbound data volumes — your primary exfiltration signal |
| **Risky Services Traffic** | A summary of lateral movement protocol activity across your environment |
| **Top Cloud Regions to Country Traffic Volume** | Geographic distribution of outbound cloud traffic — surface unexpected destination regions at a glance |
| **Known Public LLMs in Use** | AI services your workloads are currently communicating with |

Review each section and note which areas are showing elevated activity before moving to the formal investigation in Task 1.2.

> [!TIP]
> A workload appearing in more than one Hub section simultaneously is a high-confidence signal. A workload at the top of the External Data Transfer list that is also generating Malicious IP connections is not two separate issues — it is one incident with multiple observable indicators, and it warrants immediate investigation.

---

## Task 1.2 – Reading an Investigation Analysis

**1 )** From the Insights Hub, navigate to:

**Insights → Insights Agent Findings**

Click the **Properties to View** dropdown and confirm that the **Threat Hunting** persona is selected. You can select additional or alternative personas from the same dropdown if needed — multiple personas can be active simultaneously. The page will display existing investigation summaries generated for your environment.

---

**2 ) Choosing a Finding and Reading the Overview**

From the list of findings on the Insights Agent Findings page, identify one that contains at least one of the three core Tactics this course focuses on: **Lateral Movement (TA0008)**, **Exfiltration (TA0010)**, or **Command and Control (TA0011)**. The Tactic labels are visible in the summary list before you open a finding — scan them and select one that matches. Open it to load the Investigation Analysis pane.

Once inside, the **Overview** section is the first thing you see. It contains two key elements:

**Overview description** — Read the full description provided at the top of the investigation. This is the Agent's narrative summary of what it has observed — it explains the nature of the activity in plain language before you drill into the technical detail. Read it in full before moving on.

**Report Attention Level** — A severity rating of **Critical**, **High**, **Medium**, or **Low**. This is the Insights Agent's assessment of how urgently this investigation requires action. A Critical rating means something in this investigation warrants immediate response.

**ATT&CK Tactics identified** — Below the description, the Overview lists the MITRE ATT&CK Tactic IDs the Agent has found evidence for in your environment's traffic. Cross-reference each one against the Tactics you studied in Module 1:

- If you see **TA0008** — that is Lateral Movement. An attacker is moving between hosts.
- If you see **TA0010** — that is Exfiltration. Data is leaving the environment.
- If you see **TA0011** — that is Command and Control. A compromised workload is communicating with attacker infrastructure.

**Findings summary** — The Overview also lists the individual Findings associated with this investigation, each tagged with a severity level. Note which Findings are rated **Critical** and which are rated **Low** — the spread between them tells you where the Agent considers the immediate threat to be versus what is informational context. You will drill into these Findings in step 3.

> [!TIP]
> The Tactics listed in the Overview are not hypothetical — they represent patterns the Agent found in your actual network flows. The more Tactics present in a single investigation, the further along the kill chain the attacker has progressed. A finding that contains all three — TA0008, TA0010, and TA0011 — describes an attacker who is already moving laterally, exfiltrating data, and maintaining a C2 channel simultaneously.

---

**3 ) Findings**

Each ATT&CK Tactic listed in the Overview has one or more corresponding **Findings** — detailed descriptions of the specific behaviour that triggered the classification. Your goal in this section is to locate evidence of all three of the core Tactics this course has focused on: **Lateral Movement (TA0008)**, **Exfiltration (TA0010)**, and **Command and Control (TA0011)**.

Select the **Findings** section. A single Finding may contain more than one of these Tactics — if so, two Findings may be enough to cover all three. If each Finding covers only one Tactic, work through at least three Findings to make sure you have seen all three represented.

For each Finding you review:

- Identify which ATT&CK Tactic(s) it maps to. Confirm you can explain what that Tactic means from your Module 1–3 research — not just recognise the label.
- Select **View** to drill into that Finding. This opens the **Workloads in Flow** view for that Finding, showing the specific workloads involved in the detected activity. From there, select any individual workload to open a **traffic map** for that workload — a visual representation of its connections and communication patterns.
- Each of these steps — Finding → Workloads in Flow → Traffic Map — creates a new tab at the top of the pane. Use these tabs to move back and forward through the drill-down without losing your place.
- Record which workloads are implicated in each Tactic. A workload appearing in both a Lateral Movement Finding and a Command and Control Finding is significant — it suggests a single compromised host is both spreading internally and maintaining contact with attacker infrastructure simultaneously.

> [!TIP]
> If you cannot locate all three Tactics in the current findings, check whether your environment has Exfiltration or C2 signals in the **External Data Transfer** or **Malicious IP Traffic** views — the Agent may not have generated a Finding for them yet if the activity is below the threshold, but the raw signal may still be visible in those views.

---

**4 ) Workloads in Flow**

Return to the first tab at the top of the pane — the **Investigation Analysis** — and select **Workloads in Flow**. This view shows the workloads involved across all of the investigation's findings — which specific assets are implicated, and what they are communicating with.

Review the workloads listed and consider:

- What is the label and role of each workload? Does its involvement in this traffic make sense given its function?
- Does the scope of affected workloads suggest the attacker has already moved laterally — or are they still contained to a single host?
- Note the **Quarantine** option in the Actions column. You will use this in Task 2.2.

> [!IMPORTANT]
> The workloads shown here are not just suspects — they are the specific assets at risk right now. In a real incident, this list informs which workload owners need to be notified, which change windows need to be opened, and which systems may need to be taken offline. The scope of this list is the blast radius of the current incident.

---

**5 ) Recommended Actions**

Select **Recommended Actions** at the top of the Investigation Analysis, or continue scrolling down to reach it. The Insights Agent presents prioritised response steps for this investigation, each assigned a severity level (**Low**, **Medium**, **High**, or **Critical**) and targeted at a specific team within your organisation.

Review the full list of actions and identify which team each one is addressed to:

| Team | Types of actions typically assigned |
|---|---|
| **SOC** | Alert triage, investigation escalation, monitoring adjustments |
| **Incident Response** | Workload isolation, forensic investigation, containment decisions |
| **Network Security** | Firewall rule changes, port restrictions, traffic blocking |
| **Cloud / Platform Engineering** | Cloud security group changes, VPC flow log review, infrastructure isolation |
| **IAM** | Credential rotation, account suspension, access revocation |
| **Application / Database Owners** | Application-level investigation, data access review, service suspension |

> [!NOTE]
> In a live incident, Recommended Actions are worked **simultaneously** by different teams — not sequentially. The Insights Agent surfaces the right action for each function in one place, so the SOC team does not need to translate a technical finding into firewall instructions for the network team. Each team receives actions written for their specific role and toolset.

Consider the following as you review your Recommended Actions:

- Are there actions assigned to teams that would not typically be involved in a security incident in your organisation? What does that tell you about the nature of this threat?
- Which action would you prioritise if you could only act on one immediately? Does its severity rating match your own assessment?
- Are there any actions assigned to IAM or application owners that suggest the attacker may have accessed credentials or data — not just network paths?
- If you were escalating this investigation to a senior analyst or CISO, which single Recommended Action would you lead with, and why?

**Sharing findings in your organisation** — Now that you have reviewed the full investigation, consider how you would act on this information beyond the Insights console itself:

- What is the process in your organisation for notifying the teams listed in the Recommended Actions? Do you have a defined escalation path, or would you need to identify the right contacts?
- How would you communicate a Critical finding to a non-technical stakeholder — a business owner or executive — in a way they can understand and act on?
- Does your organisation have an incident response playbook that maps to findings like these? If so, does what Insights has surfaced align with the steps it prescribes?
- What records or evidence from this investigation would you preserve for a post-incident review or regulatory reporting requirement?

---

# Task 2: Analyst Actions
==========

## Task 2.1 – Analyst Verdict and Tags

**1 )** At the bottom of the **Investigation Analysis** page, select **Assign Tags**.

**2 )** Review the available verdict classifications:

| Tag | Meaning |
|---|---|
| **True Positive** | The alert fired correctly — genuine malicious activity confirmed |
| **False Positive** | The alert fired but there was no malicious activity |
| **Benign Positive** | The alert fired and is correct, but this is expected and authorised business traffic |
| **False Positive – Data Quality** | The alert logic is correct, but the underlying data is inaccurate (e.g., an internal IP misclassified as external) |
| **Undetermined** | A verdict has not yet been reached — the investigation is ongoing or requires further evidence |

> [!NOTE]
> Two additional classifications matter for understanding your detection programme quality — they do not appear as tags but are essential concepts:
> - **True Negative** — No malicious activity, and the system correctly did *not* alert. This is the desired baseline state.
> - **False Negative** — Malicious activity occurred but was *not detected*. This is the most dangerous outcome — the attack you did not see.

**3 )** Apply a verdict tag that honestly reflects what you observed. If the investigation flagged legitimate administrative RDP traffic between known hosts, **Benign Positive** is appropriate. If the activity is unexpected and unexplained, **True Positive** is the conservative and correct choice.

**4 )** Select **Comments** and add a brief investigation note. Include:
- Which ATT&CK Tactic(s) were flagged
- Which workloads were involved
- Your verdict and the reasoning behind it

> [!TIP]
> In a real SOC environment, investigation comments create a formal audit trail. A comment like *"TA0008 flagged on Finance-DB-01. Unexpected RDP from Workstation-14. No change window open. Tagging True Positive and escalating for containment."* gives any colleague the full context without re-running the investigation.

---

## Task 2.2 – Quarantine

> [!NOTE]
> The Quarantine feature is not available when working with demo data in the Illumio console. If your environment is currently using demo data, read through this task to understand the workflow — you will be able to apply it when connected to your own environment.

**1 )** Return to **Workloads in Flow** in the Investigation Analysis.

**2 )** In the **Actions** column, select **Quarantine** for a cloud workload (AWS, Azure, or GCP). Quarantine is only available for cloud virtual machines — the button will not appear for on-premises workloads.

**3 )** Read the information in the confirmation dialogue carefully — it explains exactly what quarantine does and which traffic is blocked versus preserved. Critical services (DNS, PCE communication) and SSH for responders are typically preserved so the workload remains manageable.

**4 )** Select **Quarantine** to confirm.

> [!IMPORTANT]
> In a production environment, quarantining a workload immediately restricts its network connectivity and may impact business operations. In a real incident, always confirm with the workload owner before quarantining unless the severity justifies immediate action without approval. The ATT&CK Tactic you are containing is **Lateral Movement (TA0008)** — quarantine prevents the compromised workload from being used as a pivot point to reach other hosts.

**5 )** From the left-hand Insights menu, select **Quarantine**. Locate the workload you just quarantined and select its name to open the details pane. Note the **Rules** section at the bottom of the pane — this shows the specific rules Illumio has written to enforce the quarantine on that workload.

---

**6 )** Once a workload is quarantined, you can reverse the action in two ways:

- **Same location** — return to **Workloads in Flow** in the Investigation Analysis. The **Quarantine** button in the Actions column for that workload is now labelled **Restore**. Select it to lift the quarantine.
- **Quarantine section** — from the left-hand Insights menu, select **Quarantine** to see a list of all currently quarantined workloads across your environment. Select any workload in the list and choose **Restore** to bring it back.

**7 )** Using either method, select **Restore** for the workload you quarantined. Read the restoration information and confirm.

> [!NOTE]
> In a real incident, restoration happens only after the workload is confirmed clean and the threat is fully remediated — malware removed, credentials rotated, root cause identified. For this exercise, restore immediately to return the environment to its original state.

---

**7 ) Quarantine — Cloud Workloads Only**

The Quarantine feature in Illumio Insights is available **only for cloud virtual machines in AWS, Azure, and GCP**. It is not available for on-premises workloads protected by a VEN. Quarantine is enforced through the cloud provider's native security controls — Illumio writes rules directly to the cloud provider's network controls rather than to the host.

> [!NOTE]
> Quarantine requires an **Illumio Segmentation license** in addition to Insights. Write access to the cloud account is also required — if the account was onboarded with read-only permissions, quarantine will not execute. A **Quarantine Failed** status will appear if permissions are insufficient or if the resource's controls are locked.

The enforcement model by cloud provider:

| Provider | Illumio writes quarantine rules to |
|---|---|
| **AWS** | Security Group (SG) attached to the workload |
| **Azure** | NIC-level Network Security Group (NSG) — not the subnet NSG |
| **GCP** | VPC Firewall |

> [!IMPORTANT]
> In both AWS and Azure, the same SG or NSG can be associated with more than one workload. If the control you are writing to is shared — whether an AWS Security Group attached to multiple instances, or an Azure NIC NSG attached to multiple NICs — the quarantine policy will affect every workload associated with that control, not just the one you targeted. Before quarantining a cloud workload, verify whether its SG or NSG is shared. An unintended quarantine of additional workloads in a production environment is a containment action that may be difficult to reverse quickly under incident pressure.

For Azure, NSG rules are applied in priority order — lowest number is evaluated first, and the first matching rule wins. To address this, Illumio writes its quarantine rule as an **Override Deny**, designed to sit above existing Allow rules in the priority stack. However, the Illumio documentation notes that this rule *"may take precedence over existing Allow rules, depending on the rule priority"* — meaning it is not guaranteed. If an existing rule already occupies the highest priority position, or if Illumio cannot write at the required priority due to rule quotas or locked controls, the Override Deny may land below an existing Allow. In that case the Allow matches first and the quarantine Deny is never evaluated for that traffic — the quarantine appears to apply but is silently ineffective for those traffic classes. Illumio writes to the NIC NSG only; subnet NSG rules remain unchanged.

> [!IMPORTANT]
> In all cloud environments, quarantine rule capacity is governed by CSP-defined rule quotas. If a cloud account is approaching its quota, a quarantine action may fail. Review CSP rule limits as part of your incident response preparedness — a quarantine that fails at the moment you need it most is a gap in your containment capability.

---

## Task 2.3 – Closing the ATT&CK Loop

**1 )** You have completed a full IR workflow. Map what you just did back to the MITRE ATT&CK framework:

| What Insights showed | ATT&CK Tactic | ATT&CK Technique |
|---|---|---|
| Risky Services Traffic (RDP/SMB/WinRM flows) | TA0008 Lateral Movement | T1021 Remote Services |
| Malicious IP Traffic (outbound to known bad IP) | TA0011 Command and Control | T1071 Application Layer Protocol |
| External Data Transfer anomaly | TA0010 Exfiltration | T1041 / T1567 |
| Quarantine action taken | — | Blast radius contained |

**2 )** This mapping is the core value of combining MITRE ATT&CK with Illumio Insights. Every alert becomes a named Tactic. Every Tactic points to documented Techniques, Mitigations, and Detection Strategies on the MITRE website. Every containment action maps to a specific chokepoint in the attacker's kill chain. The framework turns detection into a structured, repeatable response — not a one-off reaction.

**3 )** The groups you studied in Module 4 — APT28, APT41, APT39, Lazarus Group — all have documented profiles that include the exact Techniques Illumio Insights just flagged. The alert you investigated is not abstract; it maps to real, documented adversary behaviour. That is the practical value of the framework.

---

**✅ Module 5 Complete — Core Course Complete**

You have completed the five core modules of this course. You can now:

- Navigate the MITRE ATT&CK framework and research any Tactic, Technique, or group
- Connect ATT&CK Tactics to the specific Illumio Insights views that surface them
- Run a formal IR investigation, apply analyst verdicts, and take containment action
- Understand which APT groups use which Techniques — and what that means for your environment

---

> [!NOTE]
> **Module 6 is optional extension content** covering the ATT&CK Navigator (web-hosted, no installation required), Sub-Techniques in depth, ATT&CK Mitigations, IOCs, IOAs, and YARA rules. Estimated additional time: ~50–60 minutes. There is no time pressure — explore at your own pace.

If you have time and would like to go further, proceed to **Module 6 (Optional): ATT&CK Navigator & Defensive Coverage**.
