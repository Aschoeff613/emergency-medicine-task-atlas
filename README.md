# Emergency Medicine Task Atlas

[Explore the interactive atlas](https://aschoeff613.github.io/emergency-medicine-task-atlas/)

This atlas maps the work of a US emergency physician across a shift. Its three rings move from 12 broad responsibilities to 61 workflows and 330 individual tasks. It covers bedside care alongside work that can be harder to see, such as tracking pending results, handing off responsibility, and following up after discharge.

## Explore the map

Scroll over a branch to zoom toward it, drag to pan, and scroll back to zoom out. The **+** and **−** buttons also control zoom. Select **Full map** to return to the overview. Hover over an outer segment or tap it to inspect the task. You can also use the branch buttons below the wheel to explore with a keyboard.

The atlas opens with **Highest AI potential only** selected. Clear it to see all 330 tasks. The rings show relationships. Segment size does not measure time spent or how often a task occurs.

## Interpret the AI filters

| Control | What it shows |
| --- | --- |
| **AI augmentation heat map** | Lighter shades indicate more potential assistance, from limited to moderate to substantial. Each inner branch shows the rounded average of its tasks, weighted equally. |
| **Highest AI potential only** | The 58 tasks rated for substantial assistance. Each has an illustrative on-shift example and a clinician checkpoint. |
| **Could AI complete this task autonomously?** | Four candidates with a defined output that could be completed without routine human sign-off, assuming reliable inputs and a locally validated workflow. Each explains the conditions and who owns the next decision. |

For example, open **Diagnose → Result integration → Compare serial values**. A system could align comparable measurements by collection time and calculate the change. The physician interprets the trend alongside the patient's symptoms and other findings.

## Sources and scope

The hierarchy is an editorial synthesis informed by the [ABEM Emergency Medicine Model](https://www.abem.org/resources/em-model/) and the [ACGME Emergency Medicine Milestones](https://www.acgme.org/globalassets/pdfs/milestones/emergencymedicinemilestones.pdf). Open **Research & sources** in the atlas for the 24 references, review date, and source limitations. Individual branches also link to relevant references.

The assistance ratings and autonomy candidates are qualitative design judgments. They describe opportunities to evaluate. They do not establish clinical efficacy, safety, or measured time savings.

## Run locally

Download [index.html](./index.html) and open it in a browser. The interactive map and task data are bundled in the file. This repository publishes the same file through GitHub Pages.
