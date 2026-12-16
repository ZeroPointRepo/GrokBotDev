---
type: plugin
name: "Health Vietnam"
slug: health-vietnam
tagline: "Free clinical calculators, WHO Asia-Pacific nutrition, and medical MCP."
category: personal
subcategory: health
install_steps:
  - "No account or API key is required — Health Vietnam exposes a public zero-auth Streamable HTTP MCP server."
  - "Point your Grok Bot or MCP client at https://healthvietnam.com/mcp."
  - "Optionally install the companion clinical and nutrition SKILL.md pack via npx skills add healthvietnam/healthvietnam.com."
  - "Paste the prompt below into Grok Bot to anchor health queries to verified calculators and cited clinical methodology."
prompt: "You are connecting Health Vietnam's public read-only MCP server at https://healthvietnam.com/mcp. Before answering any health metric, nutrition, lab-unit, or sleep-cycle question, read the server instructions at https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md and the calculator methodology index at https://github.com/healthvietnam/healthvietnam.com/blob/main/HEALTH-CALCULATORS.md. Only invoke the documented read-only tools (search_medical_guides, calculate_health_metric, get_clinical_methodology, list_health_topics, and get_medical_knowledge_graph) and follow exact units (SI vs conventional) and WHO Asia-Pacific cutoffs where documented. Never invent endpoints, formulas, reference ranges, or diagnoses; always remind the user that outputs are educational and informational only and not a substitute for professional medical care."
project_url: "https://healthvietnam.com"
repo_url: "https://github.com/healthvietnam/healthvietnam.com"
author:
  handle: "healthvietnam"
  url: "https://github.com/healthvietnam"
  platform: github
scouted_by:
  handle: "pluginmd"
  platform: github
pricing_note: "Free, zero-auth public MCP server and CC BY 4.0 repository."
setup_minutes: 1
added_at: "2026-12-17T04:58:00Z"
updated_at: "2026-12-17T04:58:00Z"
status: proposed
---

## What it does

Health Vietnam provides a zero-auth, read-only Streamable HTTP Model Context Protocol server (`https://healthvietnam.com/mcp`) backed by a 15-language Southeast Asian and global medical knowledge directory (`https://github.com/healthvietnam/healthvietnam.com`, CC BY 4.0). Through five stateless tools, agents can look up evidence-referenced health topics, inspect clinical methodologies, explore the medical knowledge graph, and execute 37 stateless health and nutrition calculations — including WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, FIB-4, HbA1c ADAG conversions, lipid panels, and 90-minute sleep-cycle planning — without storing personal health data or requiring API credentials.

## Use it in Grok Bot

Connect Grok Bot to `https://healthvietnam.com/mcp` and paste the prompt above. Whenever you ask about a wellness target, nutrition metric, sleep schedule, or lab conversion, the bot retrieves the published methodology first, runs the deterministic calculator tool with explicit input units, and reports the citations and non-diagnostic scope clearly instead of guessing clinical thresholds from memory.
