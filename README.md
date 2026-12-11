# agent-ui-patterns

Open UI patterns for products where an AI agent does the work and a person stays in charge: approval requests, live progress, autonomy levels, stop and take over, session lists, and handing results back.

**Status:** just started. The May design-system Duet owns the content.

## Ground rules

- **Code first.** Each pattern is built and documented in code first; Figma follows from the code.
- **Brand-neutral.** No May branding and no Whyte typeface. Products apply their own theme.
- **May is the first consumer.** Composa and other products can adopt patterns later.

## Layout (planned)

- `patterns/<name>/`: one folder per pattern, holding a spec (`README.md`: the job it does, its states, and references) and a reference implementation.
- `docs/`: principles and the references we borrow from.

## First pattern

**Approval request:** an agent asks a person to OK an action before running it. The plan for it comes from the May Duet's spec.
