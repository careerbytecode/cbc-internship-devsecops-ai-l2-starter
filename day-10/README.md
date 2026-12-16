# Day 10: Review AI fixes

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day10.png)

> How: open Day 10 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day10.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Remove the cause
- Never hide a finding
- Never switch a control off

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-devsecops-ai-l2` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-devsecops-ai-l2.git` (first time only), then `%cd cbc-internship-devsecops-ai-l2` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p sec day-10` (it is fine if it is already there).
3. Make the file `sec/review.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== sec/review.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `sec/review.py`. Colab: start a new cell with the line `%%writefile sec/review.py`, paste the script under it and run the cell.
4. Make the file `day-10/use_review.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-10/use_review.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-10/use_review.py`. Colab: start a new cell with the line `%%writefile day-10/use_review.py`, paste the script under it and run the cell.
5. Run it from the repo folder: `python day-10/use_review.py`. Colab: `!python day-10/use_review.py`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day10.png`.
7. Open your Level 2 repo in Colab or VS Code and pull the latest files (`git pull`).
8. Write in README.md one AI fix you refused and why.
9. Finish `day-10/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day10.png` and add the line `![output](output_day10.png)`.
10. Save it on GitHub: `git add .` then `git commit -m "Day 10: Review AI fixes"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
11. Open https://github.com/<your-username>/cbc-internship-devsecops-ai-l2/tree/main/day-10 and check your files are there. Copy that address, paste it in the Day 10 box below and press Send. Day 11 opens at once.
12. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-devsecops-ai-l2` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Review the AI's fix ideas for your practice shop.

## Run
```
python day-10/use_review.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
