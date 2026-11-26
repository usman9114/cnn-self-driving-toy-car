# Brief: README diagram

Date: 2026-11-26. Mermaid diagram written by hand from the repo's own code and docs (GitHub renders Mermaid natively). No AI image was generated: labels must be exact, and Mermaid keeps the diagram editable.

## References
- [Mermaid README](https://github.com/mermaid-js/mermaid) (opened): tagline first, a plain `flowchart LR` below it. Taken: left-to-right flow, one node per stage.

Edges come from the code: `stream_client.py` connects to port 8081, `Collecting_Data.py` sends `forw/left/righ/reve/brak` to `raspi/car.py`. The dashed autopilot edge follows the README's claim; the steering loop itself was not traced in code.
