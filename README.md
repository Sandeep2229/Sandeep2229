![Sai Sandeep Mamidala · AI systems and developer tools · Computer Engineering at New York University](./header.png)

I’m a master’s student in Computer Engineering at NYU. I build AI systems that show where their answers came from and developer tools that catch problems before the next person clones the repo.

[Portfolio](https://saisandeepmamidala.com) · [Repositories](https://github.com/Sandeep2229?tab=repositories)

## Two projects to try

**[FirstRun](https://github.com/Sandeep2229/FirstRun) · Can a new contributor start the app?**

A README says `npm run dev`, but the project only defines `start`. FirstRun tries both commands in separate Docker containers and probes the HTTP endpoint. Even if the fix works, CI stays red until the instructions are corrected.

[Follow the broken example](https://github.com/Sandeep2229/FirstRun/tree/main/demo) · [Read the regression tests](https://github.com/Sandeep2229/FirstRun/blob/main/tests.js)

**[Sovereign AI Appliance](https://github.com/Sandeep2229/sovereign-ai-appliance) · Can a document assistant work offline?**

After the initial model download, disconnect the network, upload a PDF and ask a question. The assistant runs locally and returns citations you can compare with the document.

[Design decisions](https://github.com/Sandeep2229/sovereign-ai-appliance/blob/main/DECISIONS.md) · [Offline test procedure](https://github.com/Sandeep2229/sovereign-ai-appliance/blob/main/TESTING.md)

## More engineering work

| Project | What to look for |
| --- | --- |
| [Code Builder](https://github.com/Sandeep2229/code-builder) | Four agents share state. [Routing logic](https://github.com/Sandeep2229/code-builder/blob/main/graph.py) directs feedback to the agent responsible for a revision. |
| [Lineage](https://github.com/Sandeep2229/lineage) | [Compare two retrieval strategies](https://github.com/Sandeep2229/lineage/blob/main/eval.py) on questions about engineering decisions and incidents. |
| [AI Course Assistant](https://github.com/Sandeep2229/AI-Course-Assistant) | [Course-aware retrieval](https://github.com/Sandeep2229/AI-Course-Assistant/blob/main/src/retriever.py) narrows a search to the right syllabus and supporting passages. |
| [CallMap](https://github.com/Sandeep2229/CallMap) | [Python syntax tree analysis](https://github.com/Sandeep2229/CallMap/blob/main/callmap.py) flags changes such as an optional argument becoming required. |

## A result worth questioning

Does graph retrieval help Lineage answer questions about past decisions? In a [ten-question evaluation](https://github.com/Sandeep2229/lineage/blob/main/eval_results_small.json), both configurations scored **10/10** on expected terms. That tie leaves an important question open. Would the answers still cite the right decision if two documents contradicted each other?
