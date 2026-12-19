> "I use technology in order to hate it more properly." — Nam June Paik

I'm Ron Bronson. I teach urban technology at the University of Michigan and used to lead design at 18F.

A lot of my work starts with something a person has to keep straight because the software can't. I build tools that let people check what an AI agent did, challenge a decision or follow up on a promise.

[Software](https://www.ronbronson.dev) · [Design](https://www.ronbronson.design) · [Writing](https://blog.ronbronson.com) · [npm](https://www.npmjs.com/~ronbronson) · [Agent skills](https://www.skills.sh/quarterback) · [Email](mailto:ron@ronbronson.com)

## Three examples you can inspect

### The city closed the work order. The pothole is still there.

In [this 311 example](https://github.com/quarterback/project-seven/blob/main/examples/open311.py), the city marks a request `fulfilled`. The resident disputes it. The [One Stop Business Portal SDK](https://github.com/quarterback/project-seven/blob/main/docs/transaction-sdk.md) keeps the work order and the resident's objection on the same request. A reviewer can see both accounts without asking the resident to start over. [PyPI](https://pypi.org/project/project-seven-transactions/)

### The software got better instructions than the applicant.

In [a sample benefits form](https://github.com/quarterback/human-equivalent-interfaces/tree/main/cases/AD-003), the applicant sees “Monthly income.” An AI agent gets an extra instruction to report income **before taxes**. [Human-Equivalent Interfaces](https://github.com/quarterback/human-equivalent-interfaces) tests for differences like this. You can compare the original form with the version that gives everyone the same guidance. [npm](https://www.npmjs.com/package/hei-web)

### The agent said it left a file alone.

In [this test case](https://github.com/quarterback/closedtab/tree/main/examples/contradiction), the activity log shows a write to `app.py`. [ClosedTab](https://github.com/quarterback/closedtab) points to the exact event that contradicts the report. You can also compare the report with a Git diff to see what changed between commits. [npm](https://www.npmjs.com/package/closedtab)

## Permissions and human review

- **[trafficlyte](https://github.com/quarterback/trafficlyte)** checks a proposed action against your rules before your application runs it. In the [refund example](https://github.com/quarterback/trafficlyte/blob/main/examples/refund.json), an agent can issue a $25 refund with proof of purchase. A $750 refund needs a manager. A $1,250 refund exceeds the policy limit. [npm](https://www.npmjs.com/package/trafficlyte)
- **[authorityy](https://github.com/quarterback/authorityy)** lets you specify which files a coding agent may edit and which commands it may run. You record who approved the work and when permission expires in `AUTHORITIES.md`. The tool checks each request and logs the decision. [npm](https://www.npmjs.com/package/authorityy)
- **[kidpermissions](https://github.com/quarterback/kidpermissions)** checks whether a program can share a child's records with a partner for a particular purpose. When a family withdraws consent, staff can see which partners have yet to confirm deletion. [npm](https://www.npmjs.com/package/kidpermissions)

[Judgment Routing](https://github.com/quarterback/judgment-routing) describes how I decide when an agent should ask for help. [Agent After-Action Review](https://github.com/quarterback/AAR) is a Claude skill for reviewing decisions after the work is done.

## Writing and editing

- **[prosekeep](https://github.com/quarterback/prosekeep)** checks drafts against your house style. Compare two versions to spot a missing citation, a new number or a link that disappeared during a rewrite. [npm](https://www.npmjs.com/package/prosekeep)
- **[red-pen-editor](https://github.com/quarterback/red-pen-editor)** helps you find cuts that preserve the author's meaning and voice, from a few unnecessary words to a conclusion that repeats the introduction. [npm](https://www.npmjs.com/package/red-pen-editor)
- **[plain-language-default](https://github.com/quarterback/plain-as-day)** adds writing instructions based on the U.S. Federal Plain Language Guidelines to projects in Codex, Claude Code and Cursor. [npm](https://www.npmjs.com/package/plain-language-default)
- **[ux-writing](https://github.com/quarterback/ux-writing)** gives agents rules for writing and reviewing interface text, including button labels, form hints and error messages that tell people how to recover. [npm](https://www.npmjs.com/package/ux-writing)

## Other projects

- **[One Stop Business Portal](https://github.com/quarterback/project-seven)** lets you register a business in a fictional state. Several agencies process the filing in their own systems, and you enter shared information once.
- **[Snaprates](https://snaprates.app/)** simulates a state's review of food assistance decisions. An independent checker flags discrepancies in fictional case files for an eligibility worker to investigate.
- **[VarsityApex](https://github.com/quarterback/varsity-apex-sdk)** converts high school sports results into JSON and checks scores. If two schools could match the same name, it keeps the name as printed and lists both candidates. [PyPI](https://pypi.org/project/varsityapex/)
- **[Beachwave](https://github.com/quarterback/beachwave)** shows how to host live audio rooms using AT Protocol for sign-in and room records and LiveKit for audio.

## Elsewhere

[Bluesky](https://bsky.app/profile/ronbronson.com) · [W3C A2WF](https://www.w3.org/community/a2wf) · [Literal](https://literal.club/ron) · [Record Club](https://record.club/ron) · [Last.fm](https://last.fm/user/statechampion) · [GitHub Sponsors](https://github.com/sponsors/quarterback)

[![Recent Last.fm tracks](https://lastfm-recently-played.jeffreyca.workers.dev/svg?user=statechampion&theme=transparent&count=5)](https://www.last.fm/user/statechampion)
