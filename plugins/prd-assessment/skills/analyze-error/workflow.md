# Error Analysis Workflow

Use this workflow for a bug, failed test, traceback, log, error URL, command failure, unexpected output, or another observable symptom.

Reply in the language the user is using.

## Start the analysis

State these items briefly:

- **Confirmed facts:** what the supplied evidence already establishes.
- **Hypotheses:** mark proposed causes as unconfirmed until evidence supports them.
- **Mode:** diagnose first, plan after diagnosis, or fix after diagnosis.
- **Next step:** the concrete investigation step you are taking.
- **Success condition:** what evidence will complete the current analysis.

When the user supplies a diagnostic artifact, begin with diagnosis. A request to find the root cause also means diagnosis first; do not propose a fix before the cause is confirmed.

## Set the work boundary

Use one of these modes:

1. **Diagnose first:** investigate and report the confirmed cause. Do not change code.
2. **Plan after diagnosis:** confirm the cause, then describe a small set of possible fixes and wait for the user to choose.
3. **Fix after diagnosis:** confirm the cause, describe the proposed change, and ask for permission before editing code.

Do not treat an initial request to investigate or fix a problem as permission to edit before the cause is confirmed and the proposed change is described. A short reply such as “yes”, “go ahead”, or a selected option grants permission only when it clearly answers that specific request to proceed.

Permission to prepare or commit a local change does not authorize applying it to a production system. Ask separately before production changes, deployment, migrations, service restarts, or temporary production patches.

## Investigate

1. Trace the failure through the relevant code, configuration, inputs, and calls until the cause is supported by evidence.
2. Separate observed facts from assumptions. Check alternative explanations instead of anchoring on the user’s suggested cause.
3. When a function or endpoint fails for particular inputs, inspect other relevant call sites and compare their inputs and behavior.
4. Read project instructions that are present and applicable. Follow the repository’s documented conventions for code, tests, and documentation when they exist. Do not require specific instruction filenames, directories, or skill names.
5. Use project documentation when it helps establish the project’s own contract. For external libraries and services, consult authoritative documentation when their behavior or version-specific contract affects the diagnosis. State what contract you are checking.

Do not assume a particular framework, version, documentation directory, test runner, deployment model, or project architecture. Discover these from the repository and supplied evidence.

When the project uses Docker, preserve its Docker, local, and production boundaries. Do not mix host and container commands or assume their services and data are interchangeable.

## Discuss a fix

After confirming the cause, and only when the chosen mode permits, propose a small number of concrete fixes. Explain the evidence and tradeoffs for each option. Evaluate each option against the project’s architecture and prefer the one that addresses the cause through existing patterns and integration points. Avoid unnecessary layers and workarounds.

Before suggesting new helpers or integration points, search for existing equivalents. Identify relevant risks and the project’s applicable verification steps. Wait for the user’s choice or explicit permission before changing code.

## Implement and verify

After permission:

- Make the smallest change that addresses the confirmed cause.
- Follow applicable project instructions and preserve the relevant project contracts.
- Run relevant checks and tests according to project instructions and the user’s requested verification scope. Do not run checks against production data without explicit permission.
- Check that the change addresses the confirmed cause rather than masking the symptom.
- Report exact commands and observed results. If a check could not run, state the concrete blocker and what remains unverified.

## Report

Present results in this order:

1. Confirmed facts from the evidence.
2. Hypotheses and their status.
3. Confirmed cause and the code, configuration, or input path involved.
4. The next step, selected fix, or options that remain.
5. Verification results and remaining unknowns.
