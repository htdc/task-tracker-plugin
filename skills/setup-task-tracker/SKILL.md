---
name: setup-task-tracker
description: Set up a personal task tracker dashboard with a Flask server, interactive HTML dashboard, and Excel backend. Creates a fully working local task management system with table/cards/kanban views, inline editing, priority filtering, and auto-start on login.
version: 1.0.0
---

# Task Tracker Setup

Create a complete personal task tracker for the user.

## What You're Building

A local-only task management system consisting of:
1. **Flask Python server** — REST API that reads/writes an Excel file
2. **Interactive HTML dashboard** — single-page app with Table, Cards, and Kanban views
3. **Excel file** — the data store, also works standalone
4. **macOS LaunchAgent** — auto-starts the server on login

## Setup Steps

### Step 1: Ask the user for preferences
- Their name (for the dashboard title)
- Where to save the files (suggest `~/Documents/TaskTracker/` or their preferred folder)
- What port to run on (suggest 5050)
- What priority levels they want (suggest P1-Critical, P2-High, P3-Medium, P4-Low)
- Any custom workstream categories (suggest asking about their work areas)

### Step 2: Install dependencies
- Check if Python 3 is available
- Install Flask and openpyxl via pip3: `pip3 install --user flask openpyxl`

### Step 3: Create the Flask server (`task_server.py`)
The server should:
- Serve the HTML dashboard at `/`
- Provide REST API endpoints:
  - `GET /api/tasks` — read all tasks from Excel
  - `POST /api/tasks/add` — add a new task
  - `POST /api/tasks/toggle` — mark task done/not done
  - `POST /api/tasks/update` — update any field on a task
  - `POST /api/tasks/delete` — soft-delete (set Done='Deleted')
  - `POST /api/tasks/restore` — restore a deleted task
  - `POST /api/tasks/purge` — permanently remove a task
- Read/write Excel with styled headers using openpyxl
- Bind to 127.0.0.1 only (localhost, not exposed to network)
- Headers: Task Name, Priority, Stakeholder, Workstream, Board Relevant, Notes, Done, DRI, Timeline

### Step 4: Create the HTML Dashboard
Build a single HTML file with embedded CSS and JS. The dashboard must include:

**Layout:**
- Dark theme (slate/navy colour scheme)
- Header with title, task count, and Add Task button
- Stat cards showing counts per priority
- Filter buttons for each priority + All + Done
- Search box
- Three view modes: Table, Cards, Kanban

**Table View:**
- Sortable columns
- Checkbox to mark done
- Inline editing — click any cell to edit (text input for names/notes, select dropdown for priority/workstream)
- Delete button per row

**Cards View:**
- Grouped by priority
- Each card shows task name, stakeholder, workstream badges, notes

**Kanban View:**
- Columns per priority
- Cards with checkboxes

**Add Task Modal:**
- Fields: Task Name, Priority (dropdown), Stakeholder, Workstream (dropdown), Board Relevant (Yes/No), DRI, Timeline, Notes
- Keyboard shortcut 'N' to open

**Important Implementation Details:**
- Use base64 encoding for task names in inline event handlers to avoid issues with special characters (apostrophes, parentheses, quotes). Create `safeN()` and `unsafeN()` helper functions using `btoa`/`atob`.
- Use a `priCls()` function to sanitise priority names for CSS classes (strip spaces)
- Done items should keep their original priority — only set Done='Yes', don't change Priority
- Done filter shows items where Done='Yes', all other filters hide done items
- Theme summary bar below filters showing workstream breakdown when a filter is selected
- Server mode: fetch from API. Offline mode: fall back to localStorage with status indicator.

### Step 5: Create the Excel file
- Create with styled headers (dark background, white text, Calibri font)
- Add 3 sample tasks so the dashboard isn't empty
- Apply auto-filter and freeze top row

### Step 6: Set up macOS LaunchAgent
- Create a plist file at `~/Library/LaunchAgents/com.[username].tasktracker.plist`
- Configure RunAtLoad and KeepAlive
- Log to /tmp/tasktracker.log and /tmp/tasktracker.err
- Load the agent with `launchctl load`

### Step 7: Verify and launch
- Start the server
- Confirm it responds on the chosen port
- Open the dashboard URL in the default browser
- Show the user a summary of what was created and how to use it

## Important Notes
- Always bind to 127.0.0.1 (localhost only) for security
- The Excel file is the single source of truth — it can be opened in Excel/Sheets independently
- All changes are saved immediately on every action
- The dashboard works entirely in the browser with no external dependencies (no CDN, no npm)
- Keep everything in a single HTML file for simplicity
