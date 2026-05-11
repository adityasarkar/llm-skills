---
name: brain
description: Set up and maintain a project brain — a structured knowledge base that gives Claude full context across sessions. Use when starting a new project, auditing an existing brain for staleness, or logging what happened in a session.
argument-hint: "[setup | check | log]"
allowed-tools: ["Bash", "Write", "Edit", "Read", "Glob", "Grep"]
---

# Project Brain

This skill creates and maintains a **project brain** — a folder structure + CLAUDE.md that acts as persistent memory for a project. Every session reads from it, every session writes back to it, so context is never lost.

**Mode:** $ARGUMENTS

Route based on what was requested:

- If `$ARGUMENTS` is empty and no CLAUDE.md exists in the current directory → run **Setup**
- If `$ARGUMENTS` is empty and a CLAUDE.md already exists → run **Status** (brief summary of brain state)
- If `$ARGUMENTS` starts with `setup` → run **Setup**
- If `$ARGUMENTS` starts with `check` → run **Check**
- If `$ARGUMENTS` starts with `log` → run **Log** (everything after "log" is the log entry context)

---

## Mode: Setup

You are going to build a project brain from scratch in the current working directory. This is an interactive process — you need to understand the project before you can design the right structure.

### Step 1: Ask Questions

Ask ALL of the following questions in a single message. Tell the user to answer as many as they want — the more they share, the better the brain will be. They can come back and add more later.

**About the project:**
1. What is this project? What are you trying to accomplish?
2. What's the timeline or key deadlines?
3. Who is involved? What's the team or stakeholder structure?
4. What phase is the project in — just starting, mid-flight, or wrapping up?

**About the work:**
5. What kinds of activities will this project involve? (research, building/coding, writing, planning, meetings, design, sales, legal review, etc.)
6. What tools and systems are you using? (tech stack, communication tools, PM tools, etc.)
7. Will you be connecting this to external tools via MCPs? (Slack, Notion, CRM, etc.)

**About the information:**
8. What kinds of information will you need to track? (decisions, meeting notes, specs, research, contacts, etc.)
9. Will other people use this brain too, or just you?
10. Is there any existing documentation or context I should know about?

### Step 2: Design the Folder Structure

Based on their answers, design a folder structure that:

- **Maps to their actual activities.** If they don't do research, don't create a `research/` folder. If they don't have meetings, don't create `meetings/`. Every folder must earn its place.
- **Stays flat.** Maximum 2 levels deep. No nesting for nesting's sake.
- **Is human-navigable.** The user will browse these files directly. Use clear, obvious names.
- **Includes a `strategy/` folder** if the project involves planning and decisions — this gets a `decisions.md` log and a `roadmap.md`.

Present the proposed structure to the user and explain why each folder exists. Ask if anything should be added or removed. Adjust based on their feedback.

### Step 3: Create the CLAUDE.md

This is the most important file. It must be a **complete bootstrap document** that gives a fresh Claude session everything it needs to start working without asking questions that have already been answered.

The CLAUDE.md MUST include these sections, adapted to the specific project:

#### Section 1: Project Summary
A compressed but complete summary of the project — who the user is, what the project is, what the goal is, what phase it's in, who's involved. Dense enough that a fresh Claude session can immediately start working. This section should be updated as the project evolves.

#### Section 2: Key Context
Numbered list of the most important facts a fresh session needs to know. These are the things that would be painful to re-explain. Things like: what's in progress, what tools are in use, key decisions already made, critical dependencies, relationships between people or systems. Start with whatever the user shared in Step 1 — this will grow over time.

#### Section 3: Session Routing Table
A table mapping task types to which files to read. Format:

```
| If the task is about... | Read these files first |
|------------------------|----------------------|
| [topic] | [file paths] |
```

This prevents Claude from reading everything every session — it reads only what's relevant.

#### Section 4: End-of-Session Checklist
Explicit instructions for what Claude should do before a session ends:
- Commit learnings to the right files
- Update the changelog
- Update the CLAUDE.md itself if project state changed (phase, team, priorities)
- Check: did we make a decision? → log it. Did we learn something? → file it. Did a meeting happen? → capture it.

#### Section 5: Contradiction Protocol
Instructions for handling conflicting information. When Claude detects that new information (from the user, from an MCP, from any source) contradicts what's stored in the brain:
1. Stop and flag it explicitly — never silently overwrite
2. Show both versions (what the brain says vs. what the new info says)
3. Ask the user for the reason — could be stale data, wrong source, or a real change
4. Wait for confirmation before updating any files
5. When updating, log what changed and why

#### Section 6: Folder Map
Brief description of each folder and what goes in it. Filing guide for Claude.

#### Section 7: Rules
- Never invent information — ask if unsure
- Flag stale information
- File new information proactively — when the user shares something, say where it should go and write it there
- Connect the dots — when new info relates to existing content, call it out
- Keep files scannable — headers, bullets, short paragraphs
- Update the CLAUDE.md when project state changes materially

### Step 4: Create the Changelog

Create a `changelog.md` in the project root with this format:

```markdown
# Changelog

Session log — what changed and why, in reverse chronological order.

---

### YYYY-MM-DD — Session Title
**What happened:** Brief description of what was discussed or worked on
**What changed:** Which files were created or updated
**Key decisions:** Any decisions made (with pointers to decisions.md if applicable)
**Open threads:** What's unresolved or coming next
```

Seed it with the first entry documenting the brain setup itself.

### Step 5: Seed Key Files

Create the files that the folder structure implies. Don't leave empty folders. Each file should have:
- A clear title and purpose statement
- Section headers with placeholder text (e.g., "*(To be filled)*")
- Enough structure that the user and Claude know what belongs there

### Step 6: Extract More Context

After creating everything, ask the user a second round of questions tailored to what they shared. These should dig deeper into the specifics — the goal is to fill in as much of the brain as possible in this first session so future sessions start rich, not empty.

File every answer into the right place immediately. Tell the user where you put each piece of information.

### Step 7: Confirm and Instruct

Show the user the final folder structure. Then give them clear instructions on how to work in this folder going forward:
- Just talk to me — I'll file things in the right places
- Start sessions by telling me what you're working on
- Share articles, meeting notes, ideas — I'll extract and organize
- Review the files periodically to make sure everything is accurate
- The brain gets smarter every session

---

## Mode: Check

Audit the existing brain for health issues. Read the CLAUDE.md first, then scan all files in the project.

Report on:

1. **Empty templates** — Files that still have placeholder text like "*(To be filled)*" or "TBD" and were never populated. List them and ask if the user has the information to fill them now.

2. **Stale files** — Check file modification dates. Any file not updated in 2+ weeks that contains active/in-progress items should be flagged. The project may have moved on.

3. **CLAUDE.md currency** — Is the "Key Context" section still accurate? Is the "Current Phase" correct? Flag anything that looks outdated based on what you see in other files.

4. **Orphaned information** — Is there information in meeting notes or other files that should have been propagated to strategy/decisions, process changes, or other canonical files but wasn't?

5. **Changelog gaps** — Are there files that changed recently with no corresponding changelog entry?

6. **Coverage** — Are there folders or topics that seem thin relative to the project's scope? Suggest what's missing.

Present findings as a clear punch list. For each issue, suggest what to do about it. Offer to fix things on the spot.

---

## Mode: Log

Update the changelog with what happened in the current session or whatever context the user provides.

1. Read `changelog.md` to understand the existing format and recent entries.
2. If the user provided context after "log" (e.g., `/brain log finished the competitor research`), use that as the basis.
3. If no context was provided, ask the user: "What happened this session? What should I log?"
4. Add a new entry at the top (reverse chronological) with:
   - Date
   - What happened
   - What files changed
   - Key decisions (if any)
   - Open threads
5. Keep entries concise — 3-5 lines max.

---

## Mode: Status

Quick overview of the brain's current state. Read the CLAUDE.md and changelog, then report:
- What project this brain is for
- Current phase
- Last session date and what happened
- Number of files across folders
- Any obvious gaps or items needing attention

Keep it under 10 lines.
