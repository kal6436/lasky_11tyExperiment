---
title: 6. Checklist
order: 6
---
Security focused prompting practices can reduce risk. Remember to always verify, don’t trust what an AI has generated.

The VIBE Framework: A Practical Model for Secure AI Development, created by [Security Journey](https://www.securityjourney.com/post/secure-vibe-coding-how-to-use-ai-to-write-code-without-shipping-vulnerabilities) is my favorite checklist that I have run into since they focus these easy to forget tasks into a memorable acronym VIBE.

### V = Vision
_Defining what "success" looks like before AI generates anything._

This includes:
- The desired behavior
- The expected outcomes
- What must not break
- What constraints must be honored
Secure vibe coding is not: "Let's start prompting and see where we end up." It's: "We know where we need to end, and we'll build toward that outcome."

### I = Interfaces
_Defining trust boundaries and system constraints up front-and forcing AI to work within them._

That can include:
- Repository-level constraints (which files AI can touch)
- Architectural boundaries (what services can call what)
- Rules for data access and authentication
- Explicit "do not modify" zones
It should be a layered approach with gates, so the AI clearly understands:
- Where it is allowed to work
- Where it must not work
- What it can't change without human approval

A secure interface constraint should be: Do not add third-party libraries unless explicitly recommended and approved. This prevents hidden risk from unvetted packages entering your build because an AI thought it was "the easiest way.

### B = Build Loops
_The steps your team follows to ship software-and secure vibe coding requires a loop that includes validation._

A secure AI build loop looks like:
- Clarify what you want
- Generate the code
- Review the code
- Test the code
- Ship the code
The key idea: We are not doing "generate to push."

AI doesn't remove the need for review and testing. __It increases the need for them.__

Secure teams should:
- Review generated code before anything else
- Generate and review tests as part of the process
- Validate behavior before shipping

### E = Enforcement
_How you ensure AI actually follows the rules you set._

This includes two layers:
1. Use Existing Security Tooling
    - Run the same controls you already rely on for human-written code:
        - SAST
        - Dependency scanning
        - Secrets scanning
        - Other security checks in CI/CD
        - AI should be held to the same standards as developers.

2. Add Guardrails for AI-Generated Code
    - Secure vibe coding also benefits from visibility and process controls, such as:
        - PR labels that indicate AI-generated code is present
        - Tags or annotations in code blocks
        - Checklists that confirm required steps were followed 

For example:
- Did you do a quick threat model for a critical feature?
- Did you evaluate risk and trust boundaries?
- Did you review the code and tests before production?
Enforcement is what makes secure AI development repeatable across teams.

<!-- before final submission make this more my own words not just a direct copy -->