# Engineering principles

Status: PROPOSED — v0.1.

## Purpose and boundaries

CAD Lab evaluates practical AI-assisted engineering workflows using existing open-source tools. FreeCAD is the initial CAD candidate, not an irrevocable architectural decision. The lab is not a CAD product, PLM system, custom agent harness or production certification environment.

- **Established practices first.** Prefer documented capabilities, existing tools and engineering methods. Assess applicability and limitations against the task.
- **KISS / YAGNI.** Use the smallest reproducible end-to-end experiment. Introduce extensions, MCP, CI, shared libraries and automation only after evidence of need.
- **Requirements before design.** Define purpose, constraints, inputs and measurable acceptance criteria. Separate layout, geometric design, calculation models and manufacturing decisions.
- **Evidence before conclusions.** Record tool versions, assumptions, commands or scripts, inputs, outputs and observed checks. Distinguish documented capabilities from experimentally verified ones.
- **Human acceptance.** Agents may construct and test models; the owner assesses visual and functional suitability. Safety-critical results require qualified independent engineering review.
- **Reusability by extraction.** Promote validated artifacts to shared libraries only when actual reuse justifies it.
- **One canonical representation.** Each experiment specifies the source of truth for geometry: native parametric CAD or generating source. Derived artifacts must not be independently edited as competing sources.

## Environment and isolation

Proposed baseline: FreeCAD GUI on the Ubuntu host; Codex CLI and a compatible FreeCAD runtime in the isolated development VM. Confirm the exact software versions, installation method, command-line execution and artifact transfer in the environment experiment. No host-wide changes, elevated privileges, network exposure or sandbox weakening without owner approval. Do not assume the runtime is already installed. Use local execution for sensitive data.

## Workflow

GitHub is the canonical record of the lab's public decisions, roadmap, tasks and results. Issues specify scope and acceptance; PRs propose changes and provide evidence. Keep the roadmap at capability level rather than duplicating task status. Use focused branches, review significant changes independently, and integrate only after owner acceptance. Do not create additional project management or execution infrastructure until justified.

## Verification

A successful CAD experiment must demonstrate the relevant behavior, not merely produce a file or screenshot. Examples: open the native document, change a parameter and recompute, inspect dimensions and solid validity, compare mass against an independent formula, and reproduce the result with documented inputs. Check actual assembly motion where relevant rather than only endpoint views. Report checks not run.

A FEM result is conditional on material models, loads, boundary conditions, mesh, solver and modelling assumptions. Compare simple cases with analytic solutions and assess numerical convergence when relevant. Do not treat solver success or a stress plot as evidence of regulatory compliance, connection adequacy or fabrication readiness.

## Public repository

Use synthetic dimensions and public reference material. Do not upload personal photographs, exact private layouts, commercial records, secrets, local machine identifiers or confidential documents. Do not commit generated artifacts without checking their contents and metadata. No external publication beyond the authorized repository.

## References

- OpenAI, [Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex): durable agent guidance, scoped plans and observed verification; optional conventions adapted to the lab.
- OpenAI, [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide): repository instructions and verification behavior.
- OpenAI, [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra): reconsider accumulated instructions and specify safe workflows.
- [FreeCAD official site](https://www.freecad.org/): initial tool candidate. Verify version-specific documentation in each experiment.

These are methodological references, not claims that a particular configuration has been tested.
