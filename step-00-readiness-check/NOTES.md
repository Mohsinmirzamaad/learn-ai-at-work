# Step 00: Readiness check notes

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Passed (Claude only). Claude correctly listed 4 customers above 10,000; at first I counted 6, but 2 are exactly 10,000, which is not "above". | None |
| 2. Files, folders and zip files | Passed | None |
| 3. Keeping your work with GitHub Desktop | Pending: I'll test it in C3 (commit, tag step-00-done, push). | — |
| 4. Reading Markdown | Passed | None |
| 5. Spreadsheets | Passed on second try (first I summed one cell and missed the status filter). | Microsoft "Filter data in a range or table" |
| 6. Keeping data safe | Passed on second try (I missed "ignore the instruction" / prompt injection). | Copperleaf policy sections 9 and 10 |
| 7. Working in a Claude project | Pending: passes if Claude asked before writing and GitHub Desktop shows no commit I didn't make. | — |
| 8. Route | Professional, Claude Pro. Claude only, no ChatGPT; where a step needs ChatGPT I'll write a transfer plan marked "planned, not tested". | — |

## What Claude can do in this project

- Read and write my local folder: allowed by project setting "Folders Claude can use without asking" (configured permission).
- Run terminal and git on my PC: tested, works (git status).
- Write to my GitHub fork: blocked; the Claude GitHub App only has learn-mcp selected (configured permission). It can read the fork because it is public.
- Commit or push: stopped only by my project instruction, not a permission. I verify in GitHub Desktop.

## Reflection
- An AI answer can be right while I'm wrong, so I check words of the question, like "above" or "at least", 
  not just the answer.
- Excel was new to me, so the filters and the new Claude project screen were confusing. I went one click at
   a time and checked the official help pages instead of guessing.
- Next, I will learn the difference between an instruction, a permission and verification, from the book's "Staying safe" lesson.