---
type: plugin
name: "Field Ascend"
slug: field-ascend
tagline: "Connect Grok Bot to Field Ascend jobs, sites, equipment, schedules and PPM via MCP."
category: work
subcategory: scheduling
install_steps:
  - "Sign in to your Field Ascend account (free trial or paid plan with API & Integrations enabled)."
  - "In Grok Bot's connector / MCP settings, add a custom Streamable HTTP connector at https://mcp.field-ascend.com/mcp. A browser opens to sign in with OAuth 2.0 PKCE — no API key to paste."
  - "Every connection starts read-only by default. To enable opt-in writes, a master admin can switch the assistant to Read & write under Setup -> API Keys -> AI assistants."
  - "Paste the prompt below into Grok Bot so checking jobs, schedules, sites, equipment, invoices and PPM becomes a standing capability."
prompt: "You are setting up a Field Ascend integration for me inside Grok Bot. Connect to Field Ascend's hosted MCP server at https://mcp.field-ascend.com/mcp (Streamable HTTP, OAuth 2.0 PKCE — a browser window opens for me to sign in with my normal Field Ascend office account; there is no API key). First read the MCP setup guide at https://developers.field-ascend.com/guides/mcp and agent skill at https://developers.field-ascend.com/skill/SKILL.md so you follow the server's exact rules. Always call get_context first to learn my company's timezone, currency, date format, active statuses and permissions, and only call tools the server exposes — never invent a tool, field, job number, customer_id, site_id, equipment_id or engineer_id. Use read tools freely to answer my questions: search_jobs, get_job_details, get_job_stats, search_customers, get_customer_details, search_sites, get_site_details, search_equipment, get_equipment_details, list_schedules, engineer_availability, engineer_day, job_candidates, check_booking, search_invoices, search_quotes, search_tickets, search_ppm_contracts and search_ppm_schedules. Treat schedule dates and times as wall-clock time in the company timezone. Connections start read-only; if Read & write is enabled for this assistant, NEVER create or change a record (create_job, update_job, add_job_note, assign_engineer, move_booking, set_job_status, create_ticket, create_quote, move_ppm_visit) without first showing me the exact customer, site, job, engineer and date/time and waiting for my explicit confirmation. Confirm the connection by calling get_context and summarising my active job statuses and open job counts."
works_with: [QuickBooks, Stripe, Zapier]
project_url: https://field-ascend.com/en-us/ai-field-service-automation
source_url: https://developers.field-ascend.com/guides/mcp
x_handle: "FieldAscend"
author:
  handle: field-ascend
  url: https://field-ascend.com
  platform: web
pricing_note: "Free trial; API & MCP included on paid plans — see field-ascend.com/pricing."
setup_minutes: 5
added_at: "2026-12-16T11:45:00Z"
updated_at: "2026-12-16T11:45:00Z"
status: proposed
---

## What it does

Field Ascend is field service management software for engineering, HVAC, lift, electrical, fire and security, plumbing and facilities maintenance teams. Its hosted Streamable HTTP MCP server (`https://mcp.field-ascend.com/mcp`, OAuth 2.0 PKCE) lets a Grok Bot inspect jobs, customers, sites, installed equipment, engineer schedules and availability, quotes, invoices, tickets and planned preventative maintenance (PPM) schedules using your existing office account permissions and department scope.

Connections start read-only by default. When a master admin opts an assistant into Read & write under Setup -> API Keys -> AI assistants, the server also exposes operational write tools (creating jobs, adding notes, checking and booking engineer visits, updating statuses, creating customers, sites, contacts, equipment, tickets and draft quotes) with server-side safety rails — no deletes, no invoicing or payments, no cancelling or completing jobs, and no outbound customer emails or SMS.

## Use it in Grok Bot

Add the remote MCP connector at `https://mcp.field-ascend.com/mcp`, sign in via OAuth 2.0, and paste the prompt on this page. From then on you can ask in plain English: "which jobs are unscheduled this week", "who is free near Manchester tomorrow morning for job 4120", "show overdue invoices and upcoming PPM visits", or "draft a P1 callout job for Acme Site B". The bot resolves real record IDs via read tools first and always shows you the exact details and waits for your go-ahead before calling any write tool.
