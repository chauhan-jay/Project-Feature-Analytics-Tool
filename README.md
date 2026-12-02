# Project & Feature Analytics Tool

A single-file web app (`index.html`) for tracking projects, features, bugs, releases and any Excel/CSV report as interactive dashboards. There's no install and no build step: open the file in a browser and start importing data.

---

## Quick start

1. Double-click **`index.html`** to open it in Chrome, Edge or Firefox.
2. Enter the 4-digit passcode on the lock screen (see [Lock screen](#lock-screen) below).
3. Click **Add Project** and give it a name.
4. Import data into it:
   - **Import File Dataset**: upload one or more `.csv`, `.xlsx` or `.xls` files, or
   - **Import from ClickUp**: pull tasks straight from a ClickUp List.
5. Open the project to see its dashboards, charts and work items.

> An internet connection is needed the first time the page loads, because it pulls Tailwind CSS, Chart.js and SheetJS from public CDNs.

### Lock screen
The app opens behind a 4-digit passcode screen. **Logout** in the sidebar locks it again. The code is set by `DEFAULT_PASSCODE` near the end of `index.html`; change it there.

> This is a **screen lock, not security**. The passcode is visible to anyone who opens the file's source, and your data stays in your own browser either way. Don't rely on it to protect anything sensitive.

---

## Features

### 1. Projects & Datasets
- The **home page** shows headline numbers (open items, open bugs, % done, hours) and a **Things to know** list: urgent items still open, production bugs, items over estimate, overloaded or missing assignees, and the sprint with the most open bugs. Click any of them to see the items behind it.
- On a **phone**, tap the menu button (top-left) to open the sidebar.
- Projects are the top level. Each project holds one or more **datasets** (one per imported file or ClickUp List).
- **Feature Details** shows the work items under each feature, with status, priority, assignees and hours. It also shows:
  - progress (% done), hours logged vs. estimated, and estimated **hours left** on open items
  - a **Work by Status** chart: tasks, prod bugs and dev bugs at each stage (new → development → qa → uat → done)
  - each developer's workload, split into tasks, prod bugs and dev bugs
- Small actions (Back, Delete, Export, Reset, Re-import, Edit) are icon buttons. Hover over one to see what it does.
- **All Projects Summary** rolls everything up across projects.
- **Edit Work Item** lets you change any row by hand (title, type, tag, status, priority, assignees, sprint, logged and estimated hours) or delete it.

### 2. File import (CSV / Excel)
- Drag and drop or browse for one or more files. If you select several files, each becomes its own dataset.
- **Dataset Name**: if left blank, the file name is used (a number is added when that name is taken). If you type the name of an existing dataset, its data is **replaced**.
- Bugs are sorted automatically by their tag:
  - 🔴 `prod-bug`: production bug
  - 🟠 `dev-bug`: development bug
  - 🔵 `general`: standard task
- Click **Download Sample CSV** in the import dialog for a ready-made template.

**Expected columns** (from the sample template):

| Column | Example |
|---|---|
| `ID` | `CLI-101` |
| `Feature` | `CLI Engine` |
| `Title` | `Initialize Command Line Interface` |
| `Type` | `Task` / `Bug` |
| `Tag` | `general` / `prod-bug` / `dev-bug` |
| `Status` | `new` / `development` / `qa` / `uat` / `done` |
| `Priority` | `URGENT` / `HIGH` / `NORMAL` / `LOW` |
| `Assignee` | `Alex Morgan` |
| `Sprint` | `Sprint 48` |
| `TrackedHours` | `4` |
| `EstimateHours` | `3` |
| `CreatedBy` | `Project Manager` |

### 3. ClickUp import
- Connect with your **ClickUp personal API token** (ClickUp → *Settings → Apps → API Token*).
- Browse **Workspace → Space → Folder → List**, then import the List's tasks (closed tasks and subtasks included) as a new dataset.
- The token is kept only in your browser (`localStorage`) and is sent only to ClickUp's own API. There is no backend server. You can disconnect at any time to remove it.

### 4. Release Tracker
- Separate from datasets: holds **release form exports** (release type, platform, date, per-component version numbers).
- Create one with **Add Release Project**, or the **+** next to *Releases* in the sidebar, then **Import Release File** (CSV/Excel with columns like *Release Type*, *Release Platform* and version fields).
- **All Releases** lists every release, with charts by platform and type.

### 5. Charts on any view
Add extra charts to project/dataset views with **Add Chart**:

| Type | Use it for |
|---|---|
| Bar, Line | Comparing groups or trends |
| Pie, Donut | Share of a total |
| Number | A single KPI |
| Progress | A value against a **Goal / Target** |
| Table | Selected columns, with a row limit |

Each chart has a **Group By**, a **Metric** and an optional title.

### 6. Custom Dashboards
Build a dashboard from **any** CSV or Excel file. Columns are detected automatically.

- **Add Custom Dashboard**: give it a name and upload a file.
- **Add Card** offers the chart types above plus **Pivot Table** and **Compare Columns**.
- Card options include:
  - **Aggregation**: Count of Rows, Sum, Average, Min, Max
  - Show **% of total** (for Count and Sum)
  - **Order**: largest first (top 8, rest grouped as *Other*) or sheet order
  - **Sort By** / **Direction**, **Row Limit**
  - **Number Format**: Automatic, whole number, 2 decimals, percent, or currency `$` `₹` `€` `£`
- Cards can be dragged and resized.

### 7. Workbook Reports
Turn a **multi-sheet Excel workbook** (or a CSV) into a report. Each sheet becomes a table you can chart.

- **New Workbook Report** (the **+** under *Workbook Reports* in the sidebar).
- **Re-import**: upload a newer version of the workbook. Cards, links and formulas are kept and recalculated.
- **Links**: connect tables that share a column (like a VLOOKUP key) and pull columns from one table into another.
- **Formulas**: add calculated columns that work like Excel formulas, applied to every row:

  - Operators: `+ - * / ^ %`, `&` (join text), `= <> < > <= >=`
  - Functions: `IF`, `IFERROR`, `AND`, `OR`, `NOT`, `ISBLANK`, `ROUND`, `ABS`, `SUM`, `AVERAGE`, `MIN`, `MAX`, `CONCAT`, `LEN`, `UPPER`, `LOWER`, `TRIM`
  - Refer to columns as `[Column Name]`. Click a column in the dialog to insert it.
  - Look up values in other tables (use the table or sheet name in quotes):

    ```
    IF([Amount] >= [Target Amount], "Hit", "Missed")
    LOOKUP([Rep], "Reps", "Rep", "Team")
    SUMIF("Activity", "Rep", [Rep], "Revenue")
    COUNTIF("Activity", "Rep", [Rep])
    AVERAGEIF("Activity", "Rep", [Rep], "Revenue")
    ```

  Columns added through Links can be used in formulas like any other column.

### 8. Ask your data
Click **Ask your data** (bottom-right) and type a question in plain English. It's answered from your data **inside the browser**: there's no AI service, no server and no cost, and nothing is sent anywhere.

It works on work items, releases and every workbook or dashboard table. **Search in** picks the table automatically from your question and the page you're on, or you can choose one yourself.

Examples:

| Question | What it does |
|---|---|
| `How many bugs are open?` | Counts bugs whose status isn't done |
| `Who has the most open bugs?` | Groups by assignee and names the top one, including ties |
| `Total logged hours by assignee` | Adds up a number column for each group |
| `Items where logged hours > estimate hours` | Compares two columns |
| `Show urgent bugs not in qa or uat` | Filters by values, including "not" |
| `What percentage of bugs are done?` | Works out a percentage of a group |
| `Top 5 by Revenue` · `Average Revenue for Nina` | Ranks rows, or averages a number for one value |
| `Deals after March 2026` · `Count by month` | Filters or groups by date |
| `show crash bugs` | Searches the text for any other word ("crash") |

How it understands a question:
- **Values** from your data (`qa`, `URGENT`, `Sprint 49`, a person's first name) become filters. Different columns combine with AND, values in the same column with OR.
- **Column names** pick what to group by (`by status`, `which sprint`, `who`) or which number to calculate (`hours`, `revenue`).
- **Number rules**: `more than`, `under`, `at least`, `between 5 and 10`, `>`, `<=`.
- **Dates**: `in March`, `2026`, `last 30 days`, `this month`, `before`/`after`/`since`.
- **Other words** search the text of every row. Words that appear nowhere in the data are skipped, and the answer says so.

Every answer shows chips with exactly what was understood, so a wrong guess is easy to spot. Click a row in a breakdown to see its items, click a work item to open it, or use **Download CSV** to export the matching rows. If you misspell a value, it suggests the right word ("Did you mean…").

Limits: it matches words, it doesn't truly understand language. Use words that appear in your data, and rephrase if the chips show it got something wrong.

### 9. Theme
Switch between light and dark mode. Your choice is remembered in the browser.

---

## Where your data is saved

The app picks a storage mode by itself:

| Mode | When | Where data lives |
|---|---|---|
| **Local** | The file is opened straight from disk (the usual case) | This browser's `localStorage`. It survives reloads, but only on this browser and computer. |
| **Cloud** | The page is hosted somewhere that provides a Firebase config (`__firebase_config`) | Firestore, synced live across everyone using it |

Things to know:
- In **Local** mode, clearing browser data, using a private window, or opening the file in a different browser starts you with an empty app. Keep your source CSV/Excel files so you can re-import.
- Browsers limit `localStorage` to about 5–10 MB, so very large workbooks may not fit.
- In **Cloud** mode, a single saved item is limited to about 900 KB (Firestore's document cap is 1 MB).
- **Delete Permanently** cannot be undone.

---

## Tech stack

| Piece | Used for |
|---|---|
| Tailwind CSS (CDN) | Styling |
| Chart.js 4.4.1 | Charts |
| SheetJS (xlsx 0.18.5) | Reading `.xlsx` / `.xls` / `.csv` |
| Firebase 11.6.1 (Auth + Firestore) | Optional cloud sync |
| ClickUp REST API v2 | Optional task import |

Everything (HTML, CSS and JavaScript) is in the one `.html` file.

---

## Repository contents

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `README.md` | This guide |

To publish it as a website, enable **GitHub Pages** on the repository: `index.html` is served as the home page.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Page looks unstyled or charts don't appear | Check your internet connection. The libraries load from CDNs. |
| My data disappeared | You're probably in a different browser, a private window, or browser data was cleared. Re-import your files. |
| ClickUp import fails | Check the API token is correct and has access to that Workspace. Disconnect and reconnect to enter it again. |
| Bugs aren't split into prod/dev | Make sure the `Tag` column uses `prod-bug` or `dev-bug` exactly. |
| A formula shows an error | Check that column names in `[ ]` match the headers exactly, and that table names in quotes match the sheet names. |
