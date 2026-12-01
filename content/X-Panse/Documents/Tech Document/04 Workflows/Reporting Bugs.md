---
tags: [workflow, qa]
---
# Reporting and Reproducing Bugs

Report bugs in **Jira** (type *Bug*). Template:

```text
Title: [System] what happens
Steps to reproduce: 1… 2… 3…
Expected / Actual:
Frequency: always / sometimes
Version/commit and scene:
Console log / video:
```

Reproduction: open the indicated scene, use the same commit, and follow the steps. If timing is involved, record `Time.timeScale`, FPS, and whether a target was locked.
