# Step 00: Readiness Check Notes

## Check Results

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Yes | Nothing needed (used Claude Desktop) |
| 2. Files, folders and zip files | Yes | Nothing needed |
| 3. Keeping your work with GitHub Desktop | Yes | Nothing needed (used GitHub CLI instead of GitHub Desktop) |
| 4. Reading Markdown | Yes | Nothing needed |
| 5. Spreadsheets | Yes | Nothing needed |
| 6. Keeping data safe | Yes | Nothing needed |
| 7. Working in a Claude project | Partly | Nothing needed (Claude Project with my local folder and instructions; Claude showed a plan and asked before writing NOTES.md; I did not connect my GitHub fork, so Claude has no GitHub access) |
| Route chosen | Free (OmniRoute free credits in Claude Desktop) | - |


## What Claude Can Actually Do

- **Read and Edit My Files:** Yes. The folder `D:\Project\CCAO-F Bootcamp\learn-ai-at-work` is connected to Claude as its working folder. Claude has permission to Read, Write, and Edit files in this folder. This is real access, not just an assumption. I can also see this setting.
- **Run Terminal Commands:** Yes. Claude can run terminal commands using its Bash tool. These commands run in a separate Linux environment, where my project folder is also available.
- **Use Git:** Yes, technically Claude can use Git because it can run Git commands in the terminal. But my project instructions say **"Never commit or push."** This is only an instruction, not a technical restriction. So, Claude can still do it if it does not follow my instructions.
- **Read and Write My GitHub Fork:** Claude says it cannot access my GitHub fork because it does not have my GitHub login details or connection. I checked GitHub → Settings → Applications, and Claude is not listed there, so it has no GitHub app access. My `gh` login is saved on my Windows computer, but Claude uses a separate Linux environment. So, it most likely cannot use my Windows GitHub login. However, I have not tested this yet, so I cannot confirm it 100%.
- **My Safety Checks:** Since instructions are not technical restrictions, I always check `git diff` before making a commit. I also check `git log --oneline -5` before pushing. This helps me make sure that every commit is made by me and that no unwanted changes are pushed.

## Reflection

- **What I learned:** I learned that an instruction like "Never commit or push" is not a real restriction. Claude can still do it if it does not follow the instruction. The permissions I set are real, and checking every change before pushing is the best way to stay safe.
- **What was hard and how I got past it:** The guide uses GitHub Desktop, but I use GitHub CLI, and I run Claude Desktop through a custom gateway (OmniRoute) with free credits. I replaced the GitHub Desktop steps with `gh` and `git` commands, and I set up my Claude Project on my folder with the project instructions.
- **What I will learn next on my own:** I will learn how to check my code changes using `git diff` and `git log` and also how to use Github Desktop. I also want to learn how to control and limit Claude's access to my GitHub account.