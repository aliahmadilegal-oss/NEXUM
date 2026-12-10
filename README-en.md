<div align="center">
  <img src="assets/nexum-hero.svg" alt="NEXUM · AI Contract Engineering · Engineering Contracts, Beyond Drafting." width="960" />
</div>

# NEXUM v0.5 — Software Contract Engineering

**Engineering Contracts, Beyond Drafting.**

NEXUM is an AI contract engineering product delivered as a portable Agent Skill. It helps legal and delivery teams design and review the rules that govern acceptance, defect correction and milestone payment in software development agreements. Its primary focus is Persian-language agreements and Iranian law. Comparative materials inform design choices without being treated as Iranian law.

**Founder: Ali Ahmadi · Founder & Legal Engineering Architect**

[فارسی](README.md) · [Installation](INSTALL-en.md) · [Download v0.5 Skill ZIP](releases/NEXUM-v0.5-Skill.zip) · [Changelog](CHANGELOG.md)

## From contract text to an operational decision

A contract may say that delivery triggers payment, while its annex requires acceptance after testing. NEXUM separates the events, identifies the governing provisions, records what is proved and what is missing, and proposes how to make the dependencies explicit. It preserves the difference between an unproved fact and an event that did not happen.

| Discipline | What it contributes |
| --- | --- |
| Legal Knowledge Engineering | Connects relevant legal sources to decision rules and distinguishes legislation, case-specific reasoning and comparative material. |
| Contract Reasoning | Traces how an event, deadline or exception affects an obligation. |
| Contract Architecture | Maps the relationship between master agreement, statement of work, acceptance criteria and milestone terms. |
| Risk Engineering | Flags blocked tests, mismatched evidence, ambiguous triggers and payment dependencies; identifies the evidence needed to resolve them. |
| Comparative Contract Design | Adapts useful patterns, such as separate sprint approval and release acceptance, without importing foreign rules. |
| Visual Legal Intelligence | Uses compact timelines, dependency diagrams or decision tables when they make the contract easier to reason about. |

## What v0.5 covers

- Review delivery readiness, UAT, documented rejection, cure and retesting.
- Separate approval of an increment from integrated product acceptance, and distinguish operational use, subscription, warranty and payment triggers.
- Check fixed dates against event-based deadlines, scope-change authority and document precedence.
- Analyze disputed, undisputed and retained amounts when the relevant contractual conditions are available.
- Draft targeted clauses or working forms for delivery, acceptance, objections and evidence.

## Worked examples

1. [A complex software development agreement](examples/01-complex-agreement-fa.md)
2. [Conflicting obligations and a blocked dependency](examples/02-dependencies-fa.md)
3. [Redesigning an acceptance mechanism, with a visual explanation](examples/03-redesign-fa.md)

All three use fictional parties and facts. They illustrate the kind of analysis the Skill supports; they are not performance guarantees.

## Use and limitations

Install in an Agent Skills-compatible host that can load the packaged references. This release is a Skill, not a standalone application, legal database or deterministic reasoning engine. Model output can vary and can be wrong. Verify governing text, sources, calculations and remedies with a qualified professional before relying on the output. Do not upload confidential contracts to a host unless your permissions and data-handling requirements allow it.

External references are cited or discussed; linking does not grant rights in the cited material or imply endorsement.
