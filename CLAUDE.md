## Framework and pattern capture (standing rule)

- DevOS is the system of record for every reusable framework or pattern designed for any
  Macro Tech Titan platform (TitanShield, Maximus, OptimaQuant, Deal Match, EntityDocket, etc.).
- When a design is built in one product and is reusable, document it here in the same session
  it ships: system-class frameworks in `frameworks/` (must follow
  `frameworks/framework-standard.mdx`); reusable component patterns in `architecture/`.
- Add the page to `docs.json` navigation inside its existing group. Do not add, rename or
  reorder navigation groups without the owner's approval.
- Each pattern page states its status honestly (Current / Planned / Concept), which products
  use it, failure modes, when not to use it, and an implementation checklist.
- Maximus is the code base and orchestration layer: reusable code for a pattern lives in the
  MaximusAI repo; DevOS holds the design and the rules.

## Shell conventions

- Commands containing a loop, `$(...)` substitution, a multi-stage pipe, or an
  inline awk/sed program go into a script file, not the command line. Write to
  `scripts/<verb>-<noun>.sh` and run `bash scripts/<name>.sh`.
- Scratch and intermediate files go in `.scratch/` inside the repo, never the OS
  temp directory.
- Scripts take inputs as env vars or `$1`-style args, echo what they are doing,
  and exit non-zero on failure.
