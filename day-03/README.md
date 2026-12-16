# Day 3: CI workflows

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day3.png)

> How: open Day 3 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day3.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Pin actions to a commit sha
- Least permissions
- No untrusted text in shell lines

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-devsecops-ai-l2` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-devsecops-ai-l2.git` (first time only), then `%cd cbc-internship-devsecops-ai-l2` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p sec day-03` (it is fine if it is already there).
3. Make the file `sec/ci.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== sec/ci.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `sec/ci.py`. Colab: start a new cell with the line `%%writefile sec/ci.py`, paste the script under it and run the cell.
4. Make the file `day-03/use_ci.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-03/use_ci.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-03/use_ci.py`. Colab: start a new cell with the line `%%writefile day-03/use_ci.py`, paste the script under it and run the cell.
5. Run it from the repo folder: `python day-03/use_ci.py`. Colab: `!python day-03/use_ci.py`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day3.png`.
7. Open your Level 2 repo in Colab or VS Code and pull the latest files (`git pull`).
8. Finish `day-03/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day3.png` and add the line `![output](output_day3.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 3: CI workflows"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-devsecops-ai-l2/tree/main/day-03 and check your files are there. Copy that address, paste it in the Day 3 box below and press Send. Day 4 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-devsecops-ai-l2` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Check the your practice shop CI workflows.

## Run
```
python day-03/use_ci.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
