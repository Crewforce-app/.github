<div align="center">
  <a href="https://crewforce.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Crewforce-app/.github/main/profile/assets/crewforce-logo.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Crewforce-app/.github/main/profile/assets/crewforce-logo-dark.png" />
      <img alt="Crewforce" src="https://raw.githubusercontent.com/Crewforce-app/.github/main/profile/assets/crewforce-logo-dark.png" height="54" />
    </picture>
  </a>

  <h3>Staff holiday planning, without the spreadsheets.</h3>

  <p>
    One clear team calendar for holidays, sick leave, accruals, and burnout insights — across
    <strong>Web</strong>, <strong>Mobile</strong>, <strong>Slack</strong>, <strong>Microsoft Teams</strong>,
    and interactive <strong>MCP Apps</strong>.
  </p>

  <p>
    <a href="https://crewforce.app"><strong>Website</strong></a> &nbsp;·&nbsp;
    <a href="https://crewforce.app/features/mcp"><strong>MCP Apps</strong></a> &nbsp;·&nbsp;
    <a href="https://crewforce.app/docs/mcp"><strong>MCP Docs</strong></a> &nbsp;·&nbsp;
    <a href="https://crewforce.app/integrations"><strong>Integrations</strong></a> &nbsp;·&nbsp;
    <a href="https://crewforce.app/security"><strong>Security</strong></a> &nbsp;·&nbsp;
    <a href="https://app.crewforce.app/signup"><strong>Start 30-Day Free Trial</strong></a>
  </p>
</div>

<br />

<div align="center">
  <a href="https://crewforce.app">
    <img src="https://raw.githubusercontent.com/Crewforce-app/.github/main/profile/assets/og-image.png" alt="Crewforce — Staff holiday planning, without spreadsheets" width="760" />
  </a>
</div>

---

## What is Crewforce?

Crewforce replaces shared leave spreadsheets and ad-hoc approval threads with a single source of truth for team availability:

- **Rolling Team Calendar** — See who is in and who is off across departments, with regional public holidays and colour-blind pattern support.
- **Fast Approvals & Safeguards** — One-click approvals, backup approvers, clash detection, `maxOff` department limits, and locked dates.
- **Allowances, Accruals & TOIL** — Automatic pro-rata grants, carry-forward expiry rules, and part-time working schedules.
- **Burnout Board™ & Insights** — Spot overdue breaks early and track absence patterns with optional Bradford Factor reporting.
- **Works Where Your Team Works** — Native integrations for Slack, Microsoft Teams, Google Chat, Google Calendar, Outlook, iCal feeds, REST API, and MCP.
- **Enterprise-Ready Access** — SAML 2.0 SSO, TOTP 2FA, role-based privacy controls (`Standard`, `Manager`, `Director`, `Admin`), and full audit logs.

---

## Connect Crewforce via MCP

Crewforce provides a hosted **Streamable HTTP MCP Server** with **OAuth 2.1 + PKCE (`S256`)** and interactive `ui://crewforce/*.html` MCP Apps widgets for **Claude**, **Cursor**, **ChatGPT**, **Grok**, and **Gemini**.

**Endpoint:** `https://mcp.crewforce.app/mcp`

```json
{
  "mcpServers": {
    "crewforce": {
      "type": "http",
      "url": "https://mcp.crewforce.app/mcp"
    }
  }
}
```

### Available MCP Tools

| Tool | Purpose | Access |
| :--- | :--- | :--- |
| `who_is_off` | Check who is on leave or public holiday across any date window or department | Read |
| `get_my_balance` | Inspect allowance, carry-forward, TOIL, booked time, and remaining balance | Read |
| `request_leave` | Submit a time-off request with balance, clash, notice, and locked-date checks | Write |
| `list_pending_requests` | List pending leave requests awaiting manager review | Manager+ |
| `action_leave_request` | Approve, decline, or cancel a leave request with an optional note | Manager+ |
| `get_burnout_board` | Surface burnout risk scores, unused leave %, and Bradford Factor metrics | Manager / Director+ |
| `list_locked_dates` | View configured blackout / locked date rules | Read |
| `create_locked_date` | Create a locked date rule for a department or organisation | Admin |
| `delete_locked_date` | Remove a locked date rule | Admin |

Every MCP request enforces your existing Crewforce role permissions, workspace privacy settings, and audit logging. See the [MCP Documentation](https://crewforce.app/docs/mcp) for host-specific setup guides.

---

## Public Repositories

| Repository | Description |
| :--- | :--- |
| [`crewforce-claude-plugin`](https://github.com/Crewforce-app/crewforce-claude-plugin) | Official Crewforce plugin and MCP integration with ready-to-use skills for Claude, Grok, and AI assistants |

---

<div align="center">
  <a href="https://crewforce.app/privacy">Privacy Policy</a> &nbsp;·&nbsp;
  <a href="https://crewforce.app/terms">Terms of Service</a> &nbsp;·&nbsp;
  <a href="https://crewforce.app/security">Security</a> &nbsp;·&nbsp;
  <a href="mailto:dev@crewforce.app">dev@crewforce.app</a>
</div>
