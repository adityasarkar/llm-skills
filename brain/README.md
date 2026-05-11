# /brain — Project Brain for Claude Code

Give Claude a memory that lasts across every conversation.

---

## The problem

Every time you open a new Claude session, it starts from zero. It doesn't know what your project is, what you decided last week, who's on your team, or what you've already tried. You end up re-explaining the same context over and over. The longer and more complex a project gets, the worse this becomes.

## What /brain does

`/brain` gives Claude a persistent memory for your project. It creates a structured set of files in your project folder that Claude reads at the start of every session and writes back to at the end. The result: every conversation picks up where the last one left off. No re-explaining, no lost context, no starting from scratch.

## When to use it

**Use /brain when:**
- You're working on a project that will span multiple sessions — days, weeks, or months
- Multiple topics, decisions, or workstreams need to be tracked over time
- You're collaborating with others and need a shared source of truth
- You want Claude to remember what you've told it — research, decisions, meeting notes, plans
- You're tired of re-explaining your project every time you open a new window

**Don't use /brain when:**
- You have a one-off question ("how do I write a formula in Excel?")
- You're doing a single task that will be done in one session
- The project is simple enough that a single conversation covers everything you need

If you're going to talk to Claude about the same project more than 3-4 times, set up a brain. You'll thank yourself later.

## How it works

### Setup
Run `/brain` in a new project folder and Claude interviews you — what the project is, who's involved, what you need to track. Based on your answers, it builds a folder structure tailored to your project (not a one-size-fits-all template) with files seeded and ready to be filled in.

### The features

**Self-updating memory.** You don't need to maintain the brain yourself. Every time you work with Claude in the project folder, it automatically files what it learns into the right places and updates the project state. The brain gets smarter with every session.

**Instant context in every new session.** The brain includes a bootstrap file (CLAUDE.md) that gives any fresh Claude session a compressed summary of everything it needs to know — who you are, what the project is, what phase you're in, what's been decided, what's in progress. Claude reads this first and can immediately start working without asking questions you've already answered.

**Smart routing.** Claude doesn't read every file every time. The brain includes a routing table — "if the user is asking about X, read these files." This keeps sessions fast and focused.

**Contradiction detection.** When new information conflicts with what's stored in the brain — whether from you, from Slack, from Notion, or from anyone else — Claude stops and flags it. It shows you both versions and asks which is correct before changing anything. This prevents silent overwrites and keeps the brain trustworthy.

**Session changelog.** Every session gets a log entry — what was discussed, what changed, what decisions were made, what's still open. You can look at the changelog and see the full history of how the project has evolved.

**Health checks.** Run `/brain check` and Claude audits the brain for problems — files that were never filled in, information that's gone stale, notes that should have been filed somewhere but weren't. It gives you a punch list and offers to fix things on the spot.

**Human-readable.** The brain is just folders and markdown files. You can open them, read them, edit them, share them. Nothing is hidden or encoded. You should review them periodically to make sure everything is accurate.

---

## Installation

### If you're comfortable with the terminal

1. Download or clone this repository
2. Copy the `brain` folder to your Claude skills directory:

```
cp -r brain ~/.claude/skills/
```

Done. `/brain` is now available in every project folder on your machine.

### If you're not technical

Don't worry — this takes about 2 minutes.

**Step 1: Download the brain folder**

Go to the GitHub link you were sent. Click the green **"Code"** button, then click **"Download ZIP"**. Unzip the downloaded file — you'll get a folder with a `brain` folder inside it.

**Step 2: Find the right place to put it**

You need to put the `brain` folder in a hidden folder called `.claude/skills/` inside your home directory. Here's how to find it:

**On Mac:**
1. Open **Finder**
2. Press `Cmd + Shift + G` (this opens "Go to Folder")
3. Type `~/.claude/skills/` and press Enter
4. If it says the folder doesn't exist, you'll need to create it:
   - Go to `~/.claude/` first (type `~/.claude/` in the Go to Folder dialog)
   - Create a new folder called `skills` (right-click > New Folder)
   - Open the `skills` folder

**On Windows:**
1. Open **File Explorer**
2. In the address bar at the top, type `%USERPROFILE%\.claude\skills\` and press Enter
3. If it says the folder doesn't exist:
   - Go to `%USERPROFILE%\.claude\` first
   - Create a new folder called `skills`
   - Open the `skills` folder

**Step 3: Copy the brain folder**

Drag the `brain` folder from your download into the `skills` folder you just opened.

Your folder structure should now look like this:
```
.claude/
  skills/
    brain/
      SKILL.md
      README.md     (this file)
```

**Step 4: Verify it works**

Open Claude Code (terminal or web app) in any project folder and type `/brain`. If it works, you'll see the setup wizard start asking you questions.

---

## How to use it

### In the terminal (Claude Code CLI)

If you use Claude Code in the terminal, type commands directly:

```
/brain
/brain setup
/brain check
/brain log finished the research phase
```

### In Claude Code on the web (claude.ai/code)

1. Open a project in Claude Code on the web
2. In the message box, type `/brain` — you should see it appear in the autocomplete menu
3. Select it and press Enter
4. To use a specific mode, type it after: `/brain check`, `/brain log`, etc.

### In the Claude desktop app

The skill works the same way — type `/brain` in the message box. Make sure the skill is installed in your `.claude/skills/` folder as described above.

---

## Commands

### `/brain`

**What it does:** In an empty folder, it runs the full setup wizard — asks you questions about your project, then builds everything. In a folder that already has a brain, it shows a quick status summary.

**When to use it:** The very first time you start a new project. Just create a folder for your project, open Claude Code there, and type `/brain`.

**What to expect:** Claude will ask you a bunch of questions about your project — what it is, who's involved, what tools you use, what you need to track. Answer as many as you can. Then it builds your folder structure, creates all the files, and gives you instructions on how to work going forward.

### `/brain setup`

**What it does:** Forces the setup wizard to run, even if a brain already exists.

**When to use it:** If you want to redo the initial setup or significantly expand an existing brain.

### `/brain check`

**What it does:** Audits your brain for problems:

- **Empty templates** — files that were created but never filled in
- **Stale files** — files that haven't been updated in a while but contain active items
- **CLAUDE.md drift** — checks if the main context file is still accurate
- **Orphaned information** — notes from meetings or conversations that should have been filed in the right places but weren't
- **Changelog gaps** — things that changed without being logged

**When to use it:** Every couple of weeks, or whenever you feel like the brain might be getting messy or outdated.

**What to expect:** Claude gives you a punch list of issues and offers to fix them on the spot. You can say yes to all, pick which ones to fix, or skip.

### `/brain log`

**What it does:** Adds an entry to the changelog recording what happened.

**When to use it:** At the end of a session if you want to make sure it's logged, or to log something specific. You can include context:

```
/brain log had a meeting with the sales team about the new CRM setup
```

Or just type `/brain log` and Claude will ask you what to record.

---

## How it works day-to-day

Once the brain is set up, you don't need to think about it. Just work normally:

1. **Open Claude Code** in your project folder (terminal, web, or desktop app)
2. **Tell Claude what you're working on** — "I need to prep for the meeting with legal" or "let's research what Stripe does with AI"
3. **Work** — Claude reads the relevant brain files automatically and has full context
4. **When you're done**, Claude updates the brain with everything it learned and logs the session

The brain gets smarter every session. Information you share in one conversation is available in the next, without you having to re-explain anything.

---

## Tips

- **Answer the setup questions thoroughly.** The more you share upfront, the less you'll have to re-explain later. You can always talk naturally — Claude will extract the information and put it in the right place.
- **Run `/brain check` every couple of weeks.** It catches stale info and gaps before they become problems.
- **Review the files yourself periodically.** Open the project folder and skim through the files. The brain is only useful if it's accurate. If something is wrong, tell Claude and it'll fix it.
- **When Claude flags a contradiction, take 30 seconds to clarify.** It will say something like "the brain says X but you just said Y — which is correct?" This is how the brain stays trustworthy. Don't ignore it.
- **You don't need to organize anything manually.** Just tell Claude things and it files them. "I just had a call with Sarah from legal and she said..." — Claude will create a meeting note, update the legal department file, and flag any action items.
