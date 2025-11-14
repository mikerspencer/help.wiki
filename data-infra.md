## Simple data infrastructure

This page documents a simplified version of data infrastructure.
The example is a minimum working model to enable a data analysis or science team to be functional.


## Key components

* **Data**
* **Compute**
* **Code management** required to manage quality of work via version control and review. Examples of this include [Github](https://github.com/), [Bitbucket](https://bitbucket.org/), [Gitlab](https://about.gitlab.com/platform/), and more recently [Codeberg](https://codeberg.org/) and [Forgejo](https://forgejo.org/).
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

C --- S@{ shape: lin-cyl, label: "**Data**" }
C --- VC
C --- O@{ shape: docs, label: "**Output**" }
VC --- MD

O --- A
O --- Au(**Audience**)
Au --- MD
```
