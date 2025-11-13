## Simple data infrastructure

This page documents a simplified version of data infrastructure.
The example is a minimum working model to enable a data analysis or science team to be functional.


## Key components

* **Storage**
* **Compute**
* **Code management**
* **Data descriptions**
* **Output**
* **Analysts**
* **Audience**


## Diagram

```mermaid

flowchart TD

S@{ shape: lin-cyl, label: "**Storage**" } --- C@{ shape: rect, label: "**Compute**" }
C --- VC@{ shape: cloud, label: "**Code management**" }
MD@{ shape: docs, label: "**Data descriptions**" }
C --- O@{ shape: docs, label: "**Output**" }
C --- A@{ shape: manual-input, label: "Analysts"}
MD --- A
VC ---  A
O --- A
VC --- MD
O --- Au(Audience)
Au --- MD
```
