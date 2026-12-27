# Sprig

A [Druve](https://druve.ai) agent for high school students. Paste a syllabus, a teacher's message or a weekly planner. Sprig lists every homework, classwork and test by subject, with due dates and a study plan for each test.

- If a date is unclear, Sprig leaves it empty or adds a note to check it.
- It uses your own AI key, through Druve. The code never reads the key.
- If the AI can't be reached, Sprig uses its own simple rules instead. Those only understand English.
- Always check important dates with your teacher.

`index.mjs` is the whole agent. It is built from a larger project, so changes are made there, not in this file.

## Try it

    npx @druve/cli dev test index.mjs 'Biology: Cells quiz Fri 15 Jan. Math: p. 142 #1-20 due Monday'
