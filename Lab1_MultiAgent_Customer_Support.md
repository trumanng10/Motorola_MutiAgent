# Lab 1 – Multi-Agent Customer Support Triage System

## 1. Lab Title

Build a Multi-Agent Customer Support Triage System

---

## 2. Synopsis

In this lab, participants will build a simulated multi-agent customer support triage system.

The system will read customer support tickets from a CSV file, then pass each ticket through several specialised AI-style agents:

```text
Customer Ticket
   ↓
Orchestrator Agent
   ↓
Classification Agent
   ↓
Priority Agent
   ↓
Knowledge Agent
   ↓
Reply Agent
   ↓
Human Review
```

The final output is a structured CSV report showing:

```text
classification
priority
suggested fix
drafted reply
review status
```

---

## 3. Business Scenario

A service desk receives hundreds of support emails daily.

Manual triage is slow because support staff must:

```text
Read every ticket
Understand the issue
Classify the category
Decide urgency
Search knowledge base
Draft customer reply
Escalate serious cases
```

The company wants a multi-agent AI system to reduce triage time and improve consistency.

---

## 4. Learning Objectives

By the end of this lab, participants will be able to:

1. Explain what a multi-agent system is.
2. Define specialised agent roles.
3. Build a simple orchestrated support workflow.
4. Process customer support tickets from CSV.
5. Generate structured triage results.
6. Simulate agent handoff.
7. Validate agent outputs.
8. Extend the system with sentiment and SLA prediction.

---

## 5. Concepts Explained

## What is an Agent?

An agent is a specialised AI worker responsible for one task.

Example:

```text
Classifier Agent → identifies ticket category
Priority Agent → determines urgency
Knowledge Agent → suggests solution
Reply Agent → drafts customer reply
```

Each agent should have:

```text
Role
Input
Task
Output
Failure handling rule
```

---

## What is an Orchestrator?

The orchestrator coordinates the agents.

It decides:

```text
Which agent runs first
What data is passed to the next agent
What happens if an agent fails
When human review is required
```

Example:

```text
Ticket received
   ↓
Orchestrator sends ticket to Classifier Agent
   ↓
Classifier returns category
   ↓
Orchestrator sends category to Priority Agent
   ↓
Priority Agent returns urgency
```

---

## What is MCP?

MCP stands for Model Context Protocol.

MCP allows Cascade or an AI agent to connect to external systems such as:

```text
GitHub
Gmail
CRM
Slack
Database
ServiceNow
Filesystem
APIs
```

In this lab, MCP is optional. We simulate the support system using CSV files first.

Later, MCP can replace CSV with real systems:

```text
CSV demo → Gmail MCP → CRM MCP → ServiceNow MCP
```

---

## What is a Workflow?

A workflow is a repeatable sequence of steps.

For this lab:

```text
Read Ticket
→ Classify Ticket
→ Assess Priority
→ Retrieve Knowledge
→ Draft Reply
→ Mark Human Review
→ Export Result
```

---

## What is Agent Handoff?

Agent handoff means one agent passes its output to another agent.

Example:

```text
Classification Agent output:
category = API Issue

Priority Agent input:
message + category
```

---

## 6. Architecture

## Logical Architecture

```text
data/tickets.csv
   ↓
orchestrator.py
   ↓
Classifier Agent
   ↓
Priority Agent
   ↓
Knowledge Agent
   ↓
Reply Agent
   ↓
data/triage_result.csv
```

---

## Agent Architecture

```text
Customer Ticket
   │
   ▼
Orchestrator Agent
   │
   ├── Classification Agent
   │       └── Output: category
   │
   ├── Priority Agent
   │       └── Output: priority, reason
   │
   ├── Knowledge Agent
   │       └── Output: suggested fix
   │
   └── Reply Agent
           └── Output: customer reply
```

---

## 7. Tools Required

Required:

```text
Windsurf
Cascade
Python 3.10+
Node.js
Git
CSV file
```

Optional:

```text
GitHub MCP
Gmail MCP
CRM MCP
Slack MCP
ServiceNow MCP
```

Verify tools:

```bash
python --version
node -v
npm -v
git --version
```

Windows may use:

```powershell
py --version
node -v
npm -v
git --version
```

---

# 8. Step-by-Step Implementation Guide

## Step 1 – Create Project Folder

Open terminal in Windsurf.

```bash
mkdir multi-agent-support
cd multi-agent-support
```

For Windows PowerShell:

```powershell
mkdir multi-agent-support
cd multi-agent-support
```

---

## Step 2 – Initialize Node Project

```bash
npm init -y
```

This creates:

```text
package.json
```

Although the simulator uses Python, Node.js is useful because many MCP servers run using `npx`.

---

## Step 3 – Create Project Folders

Linux/macOS/Git Bash:

```bash
mkdir agents workflows data tests docs src
```

Windows PowerShell:

```powershell
mkdir agents, workflows, data, tests, docs, src
```

Recommended structure:

```text
multi-agent-support
│
├── agents
├── workflows
├── data
├── tests
├── docs
├── src
└── package.json
```

---

## Step 4 – Create Sample Ticket CSV

Linux/macOS/Git Bash:

```bash
touch data/tickets.csv
```

Windows PowerShell:

```powershell
New-Item -ItemType File -Force data\tickets.csv
```

Open `data/tickets.csv` and add:

```csv
ticket_id,customer,message
T001,ABC Bank,Our login API is failing after deployment.
T002,RetailCo,Invoice report is showing wrong totals.
T003,FastLogistics,Users cannot reset password.
T004,HealthPlus,The system is very slow during peak hours.
T005,MetroInsurance,We received a security alert for suspicious login attempts.
```

---

## Step 5 – Create Agent Definition Files

Linux/macOS/Git Bash:

```bash
touch agents/classifier_agent.md
touch agents/priority_agent.md
touch agents/knowledge_agent.md
touch agents/reply_agent.md
touch agents/orchestrator_agent.md
```

Windows PowerShell:

```powershell
New-Item -ItemType File -Force agents\classifier_agent.md
New-Item -ItemType File -Force agents\priority_agent.md
New-Item -ItemType File -Force agents\knowledge_agent.md
New-Item -ItemType File -Force agents\reply_agent.md
New-Item -ItemType File -Force agents\orchestrator_agent.md
```

---

## Step 6 – Define Classifier Agent

Open:

```text
agents/classifier_agent.md
```

Add:

```markdown
# Classification Agent

## Role
Classify customer support tickets into business or technical categories.

## Input
- ticket_id
- customer
- message

## Categories
- Login Issue
- API Issue
- Billing Issue
- Password Issue
- Performance Issue
- Security Issue
- General Support

## Output
Return JSON:

{
  "ticket_id": "",
  "classification": "",
  "confidence": "",
  "reason": ""
}

## Failure Handling
If category is unclear, classify as "General Support" and set confidence to "Low".
```

---

## Step 7 – Define Priority Agent

Open:

```text
agents/priority_agent.md
```

Add:

```markdown
# Priority Agent

## Role
Assess ticket urgency and assign priority.

## Input
- ticket_id
- customer
- message
- classification

## Priority Levels
- Critical
- High
- Medium
- Low

## Priority Rules
Critical:
- Security breach
- Production outage
- API failure affecting many users

High:
- Login issue
- Password reset affecting many users
- Billing report error

Medium:
- Single function degraded
- Non-urgent reporting issue

Low:
- General question
- Minor request

## Output
Return JSON:

{
  "ticket_id": "",
  "priority": "",
  "priority_reason": "",
  "requires_human_review": true
}

## Failure Handling
If uncertain, assign "Medium" and require human review.
```

---

## Step 8 – Define Knowledge Agent

Open:

```text
agents/knowledge_agent.md
```

Add:

```markdown
# Knowledge Agent

## Role
Suggest likely resolution steps based on ticket category.

## Input
- ticket_id
- classification
- priority
- message

## Knowledge Rules

API Issue:
- Check deployment logs
- Verify API gateway routing
- Validate environment variables
- Roll back if production impact is high

Billing Issue:
- Verify report formula
- Compare invoice source data
- Recalculate totals
- Check recent report changes

Password Issue:
- Verify password reset service
- Check email delivery
- Check identity provider logs

Performance Issue:
- Check CPU and memory
- Review database slow queries
- Inspect traffic spikes

Security Issue:
- Escalate immediately
- Review login logs
- Disable suspicious sessions
- Notify security team

## Output
Return JSON:

{
  "ticket_id": "",
  "suggested_fix": "",
  "knowledge_source": ""
}

## Failure Handling
If no matching knowledge is found, suggest escalation to Level 2 support.
```

---

## Step 9 – Define Reply Agent

Open:

```text
agents/reply_agent.md
```

Add:

```markdown
# Reply Agent

## Role
Draft a professional customer response.

## Input
- ticket_id
- customer
- message
- classification
- priority
- suggested_fix

## Tone
- Professional
- Calm
- Clear
- Helpful
- No overpromising

## Output
Return JSON:

{
  "ticket_id": "",
  "draft_reply": "",
  "review_status": "Human Review Required"
}

## Reply Rules
- Acknowledge the issue
- Mention that the support team is reviewing it
- Summarize next action
- Avoid blaming the customer
- Avoid technical overload
```

---

## Step 10 – Define Orchestrator Agent

Open:

```text
agents/orchestrator_agent.md
```

Add:

```markdown
# Orchestrator Agent

## Role
Coordinate all support triage agents.

## Workflow
1. Read ticket.
2. Send ticket to Classification Agent.
3. Send classification result to Priority Agent.
4. Send classification and priority to Knowledge Agent.
5. Send all results to Reply Agent.
6. Combine all outputs into final triage result.

## Human Review Rules
Human review is required if:
- Priority is Critical
- Confidence is Low
- Classification is General Support
- Ticket mentions security, breach, legal, finance, or production outage

## Output
Final CSV row:

ticket_id,customer,message,classification,priority,suggested_fix,draft_reply,review_status
```

---

## Step 11 – Create Workflow File

Linux/macOS/Git Bash:

```bash
touch workflows/support_triage_workflow.md
```

Windows PowerShell:

```powershell
New-Item -ItemType File -Force workflows\support_triage_workflow.md
```

Add:

```markdown
# Support Triage Workflow

## Workflow Name
/support-triage

## Steps
1. Load data/tickets.csv
2. For each ticket:
   - classify issue
   - assess priority
   - recommend solution
   - draft response
   - assign human review status
3. Export result to data/triage_result.csv

## Agents
- Classification Agent
- Priority Agent
- Knowledge Agent
- Reply Agent
- Orchestrator Agent
```

---

## Step 12 – Ask Cascade to Generate Python Simulator

In Cascade, use:

```text
Create a Python multi-agent support triage simulator.

Requirements:
1. Read tickets from data/tickets.csv.
2. Simulate Classification Agent.
3. Simulate Priority Agent.
4. Simulate Knowledge Agent.
5. Simulate Reply Agent.
6. Orchestrator must pass outputs from one agent to the next.
7. Export final output to data/triage_result.csv.
8. Include clear comments for classroom learners.
9. Do not use external paid APIs.
10. Use only Python standard library.
```

Ask Cascade to save it as:

```text
src/orchestrator.py
```

---

## Step 13 – Create Python File Manually

Linux/macOS/Git Bash:

```bash
touch src/orchestrator.py
```

Windows PowerShell:

```powershell
New-Item -ItemType File -Force src\orchestrator.py
```

Paste this starter code:

```python
import csv
from pathlib import Path


DATA_DIR = Path("data")
INPUT_FILE = DATA_DIR / "tickets.csv"
OUTPUT_FILE = DATA_DIR / "triage_result.csv"


def classify_ticket(message: str) -> dict:
    text = message.lower()

    if "api" in text:
        category = "API Issue"
        confidence = "High"
    elif "invoice" in text or "billing" in text:
        category = "Billing Issue"
        confidence = "High"
    elif "password" in text:
        category = "Password Issue"
        confidence = "High"
    elif "login" in text:
        category = "Login Issue"
        confidence = "High"
    elif "slow" in text or "performance" in text:
        category = "Performance Issue"
        confidence = "Medium"
    elif "security" in text or "suspicious" in text or "breach" in text:
        category = "Security Issue"
        confidence = "High"
    else:
        category = "General Support"
        confidence = "Low"

    return {
        "classification": category,
        "confidence": confidence,
        "classification_reason": f"Detected keywords related to {category}."
    }


def assess_priority(message: str, classification: str, confidence: str) -> dict:
    text = message.lower()

    if classification == "Security Issue" or "breach" in text:
        priority = "Critical"
    elif "failing" in text or "production" in text or classification == "API Issue":
        priority = "High"
    elif classification in ["Login Issue", "Password Issue", "Billing Issue"]:
        priority = "Medium"
    else:
        priority = "Low"

    requires_human_review = priority in ["Critical", "High"] or confidence == "Low"

    return {
        "priority": priority,
        "priority_reason": f"Priority assigned based on {classification} and message urgency.",
        "requires_human_review": requires_human_review
    }


def retrieve_knowledge(classification: str) -> dict:
    knowledge_base = {
        "API Issue": "Check deployment logs, API gateway routing, and environment variables.",
        "Billing Issue": "Verify invoice calculation logic and compare report totals with source data.",
        "Password Issue": "Check password reset service, email delivery, and identity provider logs.",
        "Login Issue": "Check authentication service, recent deployment, and user session logs.",
        "Performance Issue": "Check CPU, memory, database slow queries, and peak-hour traffic.",
        "Security Issue": "Escalate to security team, review login logs, and disable suspicious sessions.",
        "General Support": "Escalate to Level 2 support for manual analysis."
    }

    return {
        "suggested_fix": knowledge_base.get(classification, "Escalate to Level 2 support."),
        "knowledge_source": "Internal simulated knowledge base"
    }


def draft_reply(customer: str, classification: str, priority: str, suggested_fix: str) -> dict:
    reply = (
        f"Dear {customer}, thank you for contacting support. "
        f"We have classified your request as {classification} with {priority} priority. "
        f"Our team will proceed with the following initial action: {suggested_fix} "
        f"We will review the case and update you shortly."
    )

    return {
        "draft_reply": reply,
        "review_status": "Human Review Required"
    }


def process_ticket(ticket: dict) -> dict:
    classification_result = classify_ticket(ticket["message"])
    priority_result = assess_priority(
        ticket["message"],
        classification_result["classification"],
        classification_result["confidence"]
    )
    knowledge_result = retrieve_knowledge(classification_result["classification"])
    reply_result = draft_reply(
        ticket["customer"],
        classification_result["classification"],
        priority_result["priority"],
        knowledge_result["suggested_fix"]
    )

    return {
        "ticket_id": ticket["ticket_id"],
        "customer": ticket["customer"],
        "message": ticket["message"],
        "classification": classification_result["classification"],
        "confidence": classification_result["confidence"],
        "priority": priority_result["priority"],
        "suggested_fix": knowledge_result["suggested_fix"],
        "draft_reply": reply_result["draft_reply"],
        "review_status": reply_result["review_status"]
    }


def main() -> None:
    results = []

    with INPUT_FILE.open("r", newline="", encoding="utf-8") as file:
        reader = csv.DictReader(file)
        for ticket in reader:
            results.append(process_ticket(ticket))

    with OUTPUT_FILE.open("w", newline="", encoding="utf-8") as file:
        fieldnames = [
            "ticket_id",
            "customer",
            "message",
            "classification",
            "confidence",
            "priority",
            "suggested_fix",
            "draft_reply",
            "review_status"
        ]

        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(results)

    print(f"Triage completed. Results saved to {OUTPUT_FILE}")


if __name__ == "__main__":
    main()
```

---

## Step 14 – Run the Simulator

```bash
python src/orchestrator.py
```

Windows alternative:

```powershell
py src\orchestrator.py
```

Expected:

```text
Triage completed. Results saved to data/triage_result.csv
```

---

## Step 15 – View Output CSV

Linux/macOS/Git Bash:

```bash
cat data/triage_result.csv
```

Windows PowerShell:

```powershell
Get-Content data\triage_result.csv
```

---

## Step 16 – Validate Results

Ask Cascade:

```text
Review data/triage_result.csv.

Check whether every ticket has:
1. classification
2. confidence
3. priority
4. suggested_fix
5. draft_reply
6. review_status

Generate a validation summary.
```

---

## Step 17 – Create Test File

Linux/macOS/Git Bash:

```bash
touch tests/test_orchestrator.py
```

Windows PowerShell:

```powershell
New-Item -ItemType File -Force tests\test_orchestrator.py
```

Ask Cascade:

```text
Generate simple Python tests for src/orchestrator.py.

Test:
1. API issue classification
2. Security issue becomes Critical
3. Billing issue suggests billing fix
4. Output contains required fields
Use pytest.
```

---

## Step 18 – Install Pytest

```bash
pip install pytest
```

Run tests:

```bash
pytest
```

Windows:

```powershell
py -m pytest
```

---

## Step 19 – Generate Workflow Diagram

Ask Cascade:

```text
Generate a Mermaid diagram for the multi-agent customer support triage workflow.
Save it into docs/workflow_diagram.md.
```

Example:

```mermaid
flowchart TD
    A[Customer Ticket CSV] --> B[Orchestrator Agent]
    B --> C[Classification Agent]
    C --> D[Priority Agent]
    D --> E[Knowledge Agent]
    E --> F[Reply Agent]
    F --> G[Human Review]
    G --> H[Triage Result CSV]
```

---

## Step 20 – Generate Test Report

Ask Cascade:

```text
Generate docs/test_report.md summarizing:
1. Test cases
2. Expected results
3. Actual results
4. Issues found
5. Recommendations
```

---

# 9. Windsurf / Cascade Prompt Commands

Use these in Cascade.

## Prompt 1 – Create Multi-Agent Design

```text
Create a multi-agent support triage system using the files in this workspace.

Define four agents:
1. Classification Agent
2. Priority Agent
3. Knowledge Agent
4. Reply Agent

Each agent must have:
- responsibility
- input
- output
- failure handling rule
```

---

## Prompt 2 – Generate Workflow

```text
Read data/tickets.csv and generate workflows/support_triage_workflow.md.

Explain how each ticket moves from:
classification → priority assessment → knowledge recommendation → reply drafting → human review.
```

---

## Prompt 3 – Generate Python Code

```text
Generate Python code in src/orchestrator.py that:
1. Loads data/tickets.csv.
2. Simulates each agent step.
3. Passes output from one agent to the next.
4. Outputs data/triage_result.csv.
5. Uses only Python standard library.
```

---

## Prompt 4 – Validate Output

```text
Review data/triage_result.csv and check whether each ticket has:
classification, priority, suggested fix, drafted reply, and review status.
Return the result as a validation table.
```

---

# 10. MCP / Workflow / Agent Configuration

## Optional MCP Pattern

MCP is optional for this lab. The CSV file simulates external support tickets.

In a real enterprise setup, CSV can be replaced by:

```text
Gmail MCP
CRM MCP
ServiceNow MCP
Slack MCP
Database MCP
```

Example MCP configuration pattern:

```json
{
  "mcpServers": {
    "support-crm": {
      "command": "npx",
      "args": [
        "-y",
        "your-crm-mcp-server"
      ],
      "disabled": false,
      "alwaysAllow": []
    }
  }
}
```

Windsurf MCP config path:

Windows:

```text
%USERPROFILE%\.codeium\windsurf\mcp_config.json
```

macOS/Linux:

```text
~/.codeium/windsurf/mcp_config.json
```

---

# 11. Testing and Validation

Each ticket must contain:

```text
ticket_id
customer
message
classification
confidence
priority
suggested_fix
draft_reply
review_status
```

Run:

```bash
python src/orchestrator.py
pytest
```

Check output:

```bash
cat data/triage_result.csv
```

Windows:

```powershell
py src\orchestrator.py
py -m pytest
Get-Content data\triage_result.csv
```

---

# 12. Troubleshooting

## Problem: Python Command Not Found

Try:

```powershell
py --version
```

Then run:

```powershell
py src\orchestrator.py
```

---

## Problem: CSV File Not Found

Check:

```bash
ls data
```

Windows:

```powershell
dir data
```

Make sure this exists:

```text
data/tickets.csv
```

---

## Problem: Cascade Gives Vague Output

Ask for structured JSON:

```text
Return the output as JSON with fixed fields:
ticket_id, classification, priority, suggested_fix, draft_reply, review_status.
```

---

## Problem: MCP Does Not Connect

Check:

```bash
node -v
npx -v
```

Check MCP config path:

```text
%USERPROFILE%\.codeium\windsurf\mcp_config.json
```

Restart Windsurf.

Ask Cascade:

```text
List available MCP tools.
```

---

# 13. Extension Challenge

Enhance the system with:

```text
Sentiment Detection Agent
SLA Breach Prediction Agent
Escalation Agent
Quality Review Agent
```

Example additional fields:

```csv
sentiment,sla_risk,escalation_team
```

Cascade prompt:

```text
Enhance the multi-agent support triage system by adding:
1. Sentiment Detection Agent
2. SLA Breach Prediction Agent
3. Escalation Agent

Update src/orchestrator.py and data/triage_result.csv output fields.
```

---

# 14. Expected Deliverables

Participants should produce:

```text
agents/classifier_agent.md
agents/priority_agent.md
agents/knowledge_agent.md
agents/reply_agent.md
agents/orchestrator_agent.md
workflows/support_triage_workflow.md
src/orchestrator.py
data/tickets.csv
data/triage_result.csv
docs/workflow_diagram.md
docs/test_report.md
tests/test_orchestrator.py
```

---

# 15. Final Validation Checklist

| Item                          | Status |
| ----------------------------- | ------ |
| Project folder created        | □      |
| Folder structure created      | □      |
| Sample tickets created        | □      |
| Agent role files created      | □      |
| Workflow file created         | □      |
| Python orchestrator created   | □      |
| Simulator executed            | □      |
| triage_result.csv generated   | □      |
| Output validated              | □      |
| Tests created                 | □      |
| Tests passed                  | □      |
| Workflow diagram created      | □      |
| Test report created           | □      |
| Extension challenge attempted | □      |

---

# Expected Outcome

By the end of this lab, participants will understand how a multi-agent system works using a practical customer support scenario.

They will build a working simulation that shows how specialised agents can classify tickets, assess priority, recommend fixes, draft replies, and prepare cases for human review.
