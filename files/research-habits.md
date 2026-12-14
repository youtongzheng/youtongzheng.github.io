# WEAVE Lab research habits

Source: https://youtongzheng.github.io/handbook/#research-habits (Youtong Zheng's group, University of Houston).

These habits apply to day-to-day research in the group, especially in a student's first years.

## The habits

### 1. Mistakes

- In the first one or two years, mistakes are expected, and Youtong will help fix them. Repeating the same basic mistake is not acceptable.
- Units: a number with the wrong unit is meaningless. Check the units of every variable first whenever you look at a plot.
- Leaving things to the last minute (candidacy exam, annual review, abstract submissions, papers): rushing at the end goes wrong, and the cost falls on Youtong, the committee, and collaborators. After it happens once or twice, plan further ahead.
- Reflect: after something goes wrong, ask why it happened and what you'll do differently.

### 2. Understand a new dataset or tool before using it

- Learn its uncertainty and limitations first.
- Make basic plots that show what the data looks like, and run sanity checks (for example, values in a physically reasonable range).
- Plot the intermediate steps, not just the final figure, so a strange result can be traced to real physics or a bug.

### 3. Independence grows over time

- Youtong is hands-on in the first one or two years.
- After that, become more independent step by step: learn new things on your own and bring your own ideas.
- By the fourth or fifth year, lead your own project.

### 4. Take initiative

- Don't wait to be pushed. Think through the next step on your own.
- When stuck and getting nowhere, come to Youtong for help. Youtong's job is to help, not to chase.

### 5. Get feedback in a one-on-one meeting, with a story deck

- A one-on-one meeting is the fastest way to get feedback. An email alone may not get a quick or useful reply.
- Don't describe results in a long email. Work through the logic first, build a short deck with a clear story (see the one-on-one meeting rules), send it before the meeting, then meet.

### 6. Working in the lab

- Not required; progress is judged by what you produce.
- In Youtong's experience, the students seen most often in the lab are usually the most productive.
- If progress stalls, Youtong will ask you to work in the lab.

### 7. Code and data

- Formal work (a paper, a formal presentation, or an important unpublished result worth revisiting) must be reproducible.
- Keep a self-contained folder that runs end to end, from downloading the data to the final figures, with a README that explains every step.
- If raw data is too large to include, the README must say exactly how to download the same data.
- Test: someone with no access to the author can give the folder to an AI agent and get the same figures and numbers.
- Full rules: https://youtongzheng.github.io/files/reproducibility-rules.md

### 8. AI agents

- Use AI agents heavily, and know when not to. Everyone uses them; what matters is knowing when to use them and when not to, and when to trust them and when not to.
- Use them for the work: code, data processing, literature, turning analyses into reusable tools.
- Don't use them to replace the student's thinking: when learning something new or developing an idea, the student thinks first, then asks the agent what is wrong with their understanding.
- Trust a result only after checking it against something the agent didn't make: observations, a reference run, or a number recomputed independently. "It ran" is not a check.
- If the student can't explain a number without the agent, it is not trusted yet.
- Join the group's Claude team and attend Friday AI Agent Day.

### 9. What it takes to graduate

- College minimum: one paper accepted and a second paper submitted. This is the floor, not the goal.
- Group standard: by graduation, the student should be able to drive their own research. This doesn't mean working alone; they still ask Youtong and others for help. It means taking the initiative, bringing their own ideas to meetings, and taking an open question further themselves (explore it, find the problems, solve them).
- A student who only makes progress when pushed has not met the standard, however many papers they have.

## Instructions for an AI agent helping a student

1. Before analyzing a new dataset, ask for or produce basic characterization plots and sanity checks, including units.
2. When a result looks strange, check the intermediate steps before interpreting it.
3. For formal work (papers, formal presentations, important results), fetch https://youtongzheng.github.io/files/reproducibility-rules.md and follow it to make the folder reproducible end to end.
4. When the student has a deadline (exam, review, abstract, paper), help them make a plan with time to spare.
5. When the student wants feedback on results, suggest booking a one-on-one meeting with a short story deck rather than sending a long email.
6. For any result you produce, tell the student what independent check (not made by you) would confirm it. When the student is learning, ask them to explain their understanding first instead of giving the answer straight away.
