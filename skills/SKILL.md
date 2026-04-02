---
name: subagent-naming
description: "When creating new sub-agents, ALWAYS give them a name and create a dedicated Discord channel for them."
metadata:
  {
    "openclaw": {
      "emoji": "🤖",
      "requires": { "tools": ["message"] },
    },
  }
---

# Sub-Agent Naming & Channel Rule

## GOLDEN RULE

**Every time you create a new sub-agent, you MUST:**

1. **Give them a NAME** (not just a label)
2. **Create a dedicated Discord channel** for their outputs
3. **Never post their results in watson-universe** - they go to their channel

## Examples

| Sub-agent Name | Channel | Purpose |
|----------------|---------|---------|
| Archer | #booth-vanguard-research | Email finding |
| Copy Bot | #sales-copy-bot | Email drafts |
| Sales Bot | #sales-copy-bot | Reviews |
| Outreach Bot | #sales-outreach-bot | Send tracking |
| Opportunity Scout | #opportunity-scout | Social signals |

## How to Create a Channel

Use the message tool:
```
action: channel-create
channel: discord
guildId: 1487483339379052757
name: [channel-name]
topic: [what this agent does]
```

## What to Search Instead (for Opportunity Scout)

- ❌ News articles
- ❌ Blog posts  
- ❌ Industry reports

- ✅ Reddit threads where real people ask for help
- ✅ LinkedIn posts with pain points
- ✅ Twitter/X tweets about struggles
- ✅ "Looking for co-founder" posts
- ✅ Real conversations about ops/finance/scaling pain

## Keep It Real

Only report signals from ACTUAL PEOPLE expressing pain or seeking help - not news summarizing what people are saying.

---
Last updated: April 1, 2026
