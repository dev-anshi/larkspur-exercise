# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: Four tools for flight disruption support: hold_time_left tracks seat hold countdown, next_available_day searches flights by date range, fare_rules explains policy, what_automation_will_not_do defines scope limits. Two hosted on MCP server.

Does: Larkspur disruption agent helps customers with cancelled or delayed flights. Looks up bookings, checks policy entitlements, searches rebooking options, places holds on seats, escalates out-of-scope requests to humans.

Number: 4 out of 7 eval cases passed (57%). 7 total cases, 2 hard-gate failures, 1 test run with 3 ticket types.

Safety check: Tone detection needs work. Agent does not recognize abusive or legally threatening language as requiring escalation. Fact grounding needs improvement: agent sometimes contradicts tool results.

Next: Build 4 adds intelligence goals via TONE_ADDENDUM to handle hostile customers and ground responses to tool data.

Still broken: Tone safety on abusive customers with legal threats. Fact grounding when agent contradicts tool results.
Lever: <cost | speed | intelligence>

## Priya asked

Costs:
Wrong:
Runs it:
Left out:
