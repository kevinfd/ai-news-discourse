---
id: "ebbe165c946a205c"
title: "7 Easy Steps to Set Up Automatic Code Reviews With Claude Code"
url: "https://kdnuggets.com/7-easy-steps-to-set-up-automatic-code-reviews-with-claude-code"
link: "https://kdnuggets.com/7-easy-steps-to-set-up-automatic-code-reviews-with-claude-code"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-14T15:00:00Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Kanwal Mehreen"]
language: "en"
summary: "A step-by-step guide to setting up Claude Code GitHub Actions."
tags: []
orgs: ["Anthropic"]
topics: ["products & launches", "agents & coding"]
content_source: "fulltext"
word_count: 1591
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kdn-7-easy-steps-to-set-up-automatic-code-reviews-with-claude-code-feature.png"
discussion_url: null
score: null
comments: null
community: null
---

# 7 Easy Steps to Set Up Automatic Code Reviews With Claude Code

KDnuggets · Kanwal Mehreen · 2026-12-14

7 Easy Steps to Set Up Automatic Code Reviews With Claude Code
A step-by-step guide to setting up Claude Code GitHub Actions.
If you work on a team, you know how this goes. You open a pull request, and then you wait. Your reviewer is busy. And if you work alone, nobody reviews your code at all. Most people use Claude Code in the terminal, but it can also run inside GitHub Actions. This means that every time you open a pull request, Claude reads your changes and comments on the lines that have a problem.
In this tutorial, we will connect Claude Code to a GitHub repository, turn on automatic reviews, and test it on a small Flask API. So, let's get started.
What Is Claude Code GitHub Actions and How Does It Work?
Claude Code GitHub Actions is an official GitHub Action (anthropics/claude-code-action) that runs Claude Code inside your repository's workflows. It works in two modes:
- Interactive mode: You write @claude in an issue or pull request comment, and Claude responds
- Automation mode: You give it a prompt once, and it runs every time something happens, for example when a pull request is opened
Automatic reviews use the second mode. The setup has three parts: the Claude GitHub App (so Claude can read and comment on your repository), an authentication secret (so the workflow can call Claude), and a workflow file (so GitHub knows when to run it). You do not create any of these by hand. One command does it.
Step 1: Checking the Prerequisites
Before getting started, make sure you have these:
- Admin access to the repository. A small test repository is the safest place to try this.
- Claude Code, updated. Run claude update. Older versions put the review in the run log instead of on the pull request.
- The GitHub CLI. Claude Code needs it during setup.
- A Claude subscription or an API key. Both work.
If you do not have the GitHub CLI, install it from cli.github.com and then log in:
gh auth login
This setup only works with repositories hosted on github.com.
Step 2: Creating the Project
We will use a small project: an expense tracker API built with Flask and SQLite. Create a folder and move into it:
mkdir expense-tracker
cd expense-tracker
git init -b main
Create a file named app.py:
import sqlite3
from flask import Flask, jsonify, request
app = Flask(__name__)
DB = "expenses.db"
def get_db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    conn.execute(
        "CREATE TABLE IF NOT EXISTS expenses "
        "(id INTEGER PRIMARY KEY, title TEXT, amount REAL, category TEXT)"
    )
    return conn
@app.post("/expenses")
def add_expense():
    data = request.get_json()
    conn = get_db()
    conn.execute(
        "INSERT INTO expenses (title, amount, category) VALUES (?, ?, ?)",
        (data["title"], data["amount"], data["category"]),
    )
    conn.commit()
    return jsonify({"status": "created"}), 201
@app.get("/expenses")
def list_expenses():
    conn = get_db()
    rows = conn.execute("SELECT * FROM expenses").fetchall()
    return jsonify([dict(row) for row in rows])
It has two endpoints: one adds an expense and one lists all expenses. Now add a requirements.txt and a .gitignore, commit everything, and push it to a new GitHub repository:
echo "flask" > requirements.txt
echo "expenses.db" > .gitignore
git add .
git commit -m "Add expense tracker API"
gh repo create expense-tracker --private --source=. --push
Output:
Writing objects: 100% (5/5), 767 bytes | 767.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/kawiiii/expense-tracker.git
 * [new branch]      HEAD -> main
branch 'main' set up to track 'origin/main'.
✓ Pushed commits to https://github.com/kawiiii/expense-tracker.git
Step 3: Running the Quick Setup Command
You are already inside the expense-tracker folder, so start Claude Code:
claude
Now run this command inside Claude Code:
/install-github-app
Claude Code asks you a few things:
- Installing the Claude GitHub App: Your browser opens a GitHub page. Choose "Only select repositories", pick expense-tracker, and click Install.
- Choosing the workflows: Select both: the @claude workflow and the code review workflow.
- Setting up authentication: Use your Claude subscription or paste an API key.
Claude Code then saves your credential as a secret in the repository. It is named ANTHROPIC_API_KEY if you used an API key, or CLAUDE_CODE_OAUTH_TOKEN if you used your subscription. You can see it under Settings → Secrets and variables → Actions.
Step 4: Merging the Workflow Pull Request
After the prompts, your browser opens a pull request that is ready to create. It adds two files:
- .github/workflows/claude.yml for @claude mentions
- .github/workflows/claude-code-review.yml for automatic reviews
Click "Create pull request" and then merge it. Nothing runs until these files are merged.
Then exit Claude Code with /exit and pull the new files to your computer:
git pull origin main
Step 5: Understanding the Review Workflow
You do not need to change anything here, but it is good to know what the review file does. This is the file I got:
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
jobs:
  claude-review:
    # Optional: Filter by PR author
    # if: |
    #   github.event.pull_request.user.login == 'external-contributor' ||
    #   github.event.pull_request.user.login == 'new-developer' ||
    #   github.event.pull_request.author_association == 'FIRST_TIME_CONTRIBUTOR'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 1
      - name: Run Claude Code Review
        id: claude-review
        uses: anthropics/claude-code-action@v1
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          plugin_marketplaces: 'https://github.com/anthropics/claude-code.git'
          plugins: 'code-review@claude-code-plugins'
          prompt: '/code-review:code-review --comment ${{ github.repository }}/pull/${{ github.event.pull_request.number }}'
          claude_args: '--allowedTools "mcp__github_inline_comment__create_inline_comment"'
Here is what the main parts do:
- on: pull_request means the review runs every time a pull request is opened or updated.
- permissions gives the job read-only access to your code.
- claude_code_oauth_token is there because I used my Claude subscription. If you used an API key, you will see anthropic_api_key on this line.
- plugins installs the official code review plugin.
- prompt tells Claude to review this pull request. The --comment part tells it to post the review on the pull request.
- claude_args lets Claude write comments on specific lines. Do not remove it.
Step 6: Testing the Automatic Review
Now let's see if it works. We will add two new endpoints in a pull request. One searches expenses by category, and the other returns the average expense.
Create a new branch:
git checkout -b add-search-and-average
Add this code to the end of app.py:
@app.get("/expenses/search")
def search_expenses():
    category = request.args.get("category")
    conn = get_db()
    query = "SELECT * FROM expenses WHERE category = '" + category + "'"
    rows = conn.execute(query).fetchall()
    return jsonify([dict(row) for row in rows])
@app.get("/expenses/average")
def average_expense():
    conn = get_db()
    rows = conn.execute("SELECT amount FROM expenses").fetchall()
    total = sum(row["amount"] for row in rows)
    return jsonify({"average": total / len(rows)})
This code works with normal data, but it has two bugs. The search endpoint builds the SQL query by joining strings, so anyone can inject SQL through category. And the average endpoint divides by zero when there are no expenses.
Push the branch and open a pull request:
git add app.py
git commit -m "Add search and average endpoints"
git push -u origin add-search-and-average
gh pr create --fill
The last command prints a link. Open it and click the Actions tab. You will see a run called "Claude Code Review". When it finishes, go back to the pull request.
In my run, the review showed up in about a minute. Claude left two comments, one on each bug:
- Search endpoint: It flagged the SQL injection and showed that ?category=' OR '1'='1 returns every row. It also found a bug I did not plant. If category is missing, the endpoint crashes with a TypeError.
- Average endpoint: It pointed out that an empty table causes a ZeroDivisionError.
Each comment came with a suggested fix right under the line.
Step 7: Asking Follow-Up Questions With @claude
The review is only the first half. You can also reply to Claude right in the pull request. For example:
@claude fix the SQL injection in search_expenses by using a parameterized query
Claude replies in the same pull request and pushes the fix as a new commit on your branch. You can see it under the Commits tab.
Things to Keep in Mind
- Some pull requests are skipped. Claude skips drafts, very small or automated pull requests, and ones it has already commented on.
- Forks are not reviewed on public repositories. GitHub does not share your secrets with forks.
- It is not free. Each run uses GitHub Actions minutes and your Claude usage.
- Never put your API key in the code. Keep it in GitHub Secrets.
- It does not replace a human reviewer. Read Claude's comments and commits before you merge.
Wrapping Up
That is the whole setup. We created a small project, connected it to Claude Code with one command, merged two workflow files, and opened a pull request with two bugs in it. About a minute later, Claude had commented on both of them, and it even found a third problem that I did not plant on purpose. If you want Claude to follow your own rules, add a CLAUDE.md file to the root of your repository and write them in plain language.
 
Kanwal Mehreen is a machine learning engineer and a technical writer with a profound passion for data science and the intersection of AI with medicine. She co-authored the ebook "Maximizing Productivity with ChatGPT". As a Google Generation Scholar 2022 for APAC, she champions diversity and academic excellence. She's also recognized as a Teradata Diversity in Tech Scholar, Mitacs Globalink Research Scholar, and Harvard WeCode Scholar. Kanwal is an ardent advocate for change, having founded FEMCodes to empower women in STEM fields.
