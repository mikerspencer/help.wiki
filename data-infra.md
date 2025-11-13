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

A@{ shape: manual-input, label: "**Analysts**"} --- VC@{ shape: cloud, label: "**Code management**" }
A --- C@{ shape: rect, label: "**Compute**" }
A --- MD@{ shape: docs, label: "**Data descriptions**" }

C --- S@{ shape: lin-cyl, label: "**Storage**" }
C --- VC
C --- O@{ shape: docs, label: "**Output**" }
VC --- MD

O --- A
O --- Au(**Audience**)
Au --- MD
```
