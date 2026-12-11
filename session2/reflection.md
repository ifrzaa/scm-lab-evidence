\# Session 2 Reflection



\## Q1. How do Issues and pull requests together support change control?

An Issue records why a change is needed and what "done" means. A pull request holds the actual change and its review. Linking them with "Closes #1" connects the change to its reason. Anyone can later see why a file changed and who checked it.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

Both branches started from the same commit. Both changed the same line of conflict-demo.md in different ways. Git could not pick the right one, so I had to decide. A team can reduce conflicts by pulling often, keeping branches short, and agreeing who works on which file.



\## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review before the change goes in. Mistakes or secrets could reach main without anyone seeing them. There would be no discussion record linked to the change. It would also be harder to trace a change back to its Issue.

