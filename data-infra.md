## Simple data infrastructure

This page documents a simplified version of data infrastructure.
The example is a minimum working model to enable a data analysis or science team to be functional.


## Key components

* **Storage**
* **Compute**
* **Code management**
* **Data descriptions**
* **Output**


## Diagram

```mermaid

flowchart TD

S@{ shape: lin-cyl, label: "**Storage**" } --- C@{ shape: rect, label: "**Compute**" }
C --- VC@{ shape: cloud, label: "**Code management**" }
MD@{ shape: docs, label: "**Data descriptions**" }
C --- O@{ shape: docs, label: "**Output**" }
C --- A@{ shape: manual-input, label: "User Input"}
MD --- A@{ shape: manual-input, label: "User Input"}
VC ---  A@{ shape: manual-input, label: "User Input"}
O --- Au(Audience)
```
