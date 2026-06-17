# Feedback — Learned Rules

<!-- 
Add learned rules below using this format:

## Rule title
Short description of the rule.

**Why:** The reason this rule exists — the incident or pattern that generated it.

**How:** How to apply it concretely.

---
-->

<!-- Example entry — delete when you have real ones:

## Example: validate URLs before applying config
Before committing any config change with a URL/hostname, curl each one.

**Why:** A wrong hostname in a config file went undetected until production — a simple curl would have caught it.

**How:**
1. Extract all URLs/hosts from the diff
2. `curl -s -o /dev/null -w "%{http_code}" https://<host>` for each
3. 000 or unexpected status = wrong host — stop and verify

---
-->
