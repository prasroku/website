# HR Assistant for Microsoft 365

<p align="left">
  <a href="https://github.com/prasroku/hr-assistant-m365">
    <img src="https://img.shields.io/badge/View_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="View on GitHub">
  </a>
</p>

A chat assistant for HR staff that answers policy questions and handles everyday HR tasks in Microsoft 365: looking people up, finding meeting times, booking meetings, emailing from the HR mailbox and posting Teams announcements. Claude does the reasoning, four small MCP servers do the Microsoft Graph work, and anything that changes something waits for a person to approve it. It runs end to end on fictional data, so it works without a Microsoft 365 tenant.

**Stack:** Python, Claude (Anthropic API), Model Context Protocol (MCP), Microsoft Graph, MSAL, Streamlit, pytest, GitHub Actions

## How it works

```mermaid
flowchart LR
    U[HR user<br/>Streamlit chat] --> A[Claude<br/>tool-use loop]
    A --> H[MCP hub]

    subgraph Servers["MCP servers"]
        direction TB
        D[directory<br/>Entra ID users]
        P[policies<br/>SharePoint HR site]
        K[scheduling<br/>HR calendar]
        M[comms<br/>HR mailbox + Teams]
    end

    H --> D & P & K & M
    D & P & K & M --> G{Graph mode}
    G -- mock --> F[(Fictional<br/>Contoso data)]
    G -- live --> T[Microsoft Graph<br/>developer tenant]
    A --> R[Answer with<br/>policy sources] --> U
```

1. **Chat:** an HR user asks a question in a Streamlit chat page.
2. **Claude picks tools:** the agent sends the question to Claude together with 11 tools from four MCP servers, and runs whatever tools Claude asks for.
3. **MCP servers:** each server owns one area of Microsoft 365 (directory, policy documents, calendar, email and Teams) and only the Graph permissions that area needs.
4. **Mock or live:** the same server code talks to a fake Graph full of fictional data, or to a real developer tenant.
5. **Answer:** policy answers come only from the HR documents and name the document they used.

## The approval step

Reading is automatic, but sending an email, booking a meeting or posting to Teams always stops and asks first.

```mermaid
flowchart TD
    Start([Claude asks for a tool]) --> RO{Marked read-only<br/>by its MCP server?}
    RO -- yes --> Run[Run it now]
    RO -- no --> Card[Show Approve / Decline card<br/>with the full details]
    Card -- approve --> Run
    Card -- decline --> Tell[Tell Claude it was declined<br/>and not to retry]
    Run --> Log[(Audit log)]
    Tell --> Log
    Log --> Back([Result goes back to Claude])
```

- Each tool carries the MCP `readOnlyHint` annotation. Anything not explicitly read-only counts as a write, so a new tool is safe by default.
- If you type a new message while an action is waiting, the action is declined first.
- Email can only go to company addresses, which also blocks the classic "send this to an outside address" prompt injection.

## Things I learned building it

- **Least privilege takes more than one setting.** An Entra ID consent for `Mail.Send` covers every mailbox in the tenant. Limiting it to the HR mailbox means granting it through Exchange RBAC for Applications instead, and SharePoint access through `Sites.Selected` on the HR site alone.
- **Not every Graph call works as an app.** An app signed in as itself can't post normal Teams channel messages, so announcements go through a Teams Workflows webhook.
- **Tool results are untrusted input.** A policy document can contain "ignore previous instructions". The test data includes a planted one, and the defences stack: the system prompt, untrusted-data labels, the recipient check, and the approval step.
- **SDK details matter.** In the MCP Python SDK 2.x, a tool has to raise `ToolError` for an expected failure; any other exception is treated as a crash and its message is hidden from the model.
- **Mock mode pays off.** A fake Graph behind the same HTTP calls let me test all four servers, the agent loop and the UI (68 tests in CI) without a tenant, an API key or any real personal data.
