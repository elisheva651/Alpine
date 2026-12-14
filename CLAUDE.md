# Alpine GPS

A standalone handheld hiking GPS (Raspberry Pi Pico) and a plan tool used at home. No firmware exists yet; the project is in product definition.

## Files

| File | Role |
|------|------|
| [product.md](product.md) | Product behaviour. The reference for all development. |
| [HW.md](HW.md) | Parts, wiring, pin allocation, open hardware questions. The reference for hardware. |
| [REVIEW.md](REVIEW.md) | The questions to close before implementation, in groups A to D, and the decisions taken. Read it first to see where the work stands. |
| [README.md](README.md) | Short introduction only. It must not repeat content from product.md or HW.md. |
| [design/screen-simulator.html](design/screen-simulator.html) | Interactive illustration of the device screens and buttons. Follows product.md; where they differ, product.md wins. Its "Map" option shows a real map (OpenTopoMap) at three levels of detail, which needs internet. |
| [design/plan-tool-simulator.html](design/plan-tool-simulator.html) | Prototype of the plan tool: days, screenshots placed by hand or by matched points, fit suggestion. A sketch to try ideas; not a decision record. Needs internet for the map. |
| TASKS.md | The owner's personal task list. Not tracked by git; may not exist. |

## Rules

- **Implementation does not start** until every group in REVIEW.md is closed.
- **Every decision goes into product.md or HW.md,** and the question is closed in REVIEW.md with a one-line summary. The files must never disagree; if they do, fix it before anything else.
- **Mark status** in product.md as V1, Future or Open, as described at the top of that file.
- **Keep question numbers stable** in REVIEW.md, product.md and HW.md, so they can be referred to by number.
- **Mark unverified hardware facts** as "to be confirmed" or "not yet checked on the board on hand".
- **The owner is not an electronics specialist.** Explain hardware terms in plain words, give one question at a time with pros and cons and a recommendation, and do not assume knowledge of components.
