# 6monthreset
own your 2027


Here is a concise README covering setup, daily workflow, and how to get the most out of every view in **Growth Tracker**.

---

# Growth Tracker

A single-file, 6-month (25-week) work and health log designed around **proof-based milestones**, weekly planning, and 8-week health trends.

## Getting Started

1. **Open the file:** Save the HTML as `growth-tracker.html` and open it in any browser (or run it inside an environment with `window.claude` storage).
   - In a standard browser, changes auto-save to `localStorage` (`growth-tracker-v2`), indicated by **Saved in this browser** in the sidebar/header.
2. **Configure your baseline in `#settings`:**
   - **Roadmap:** Set your **Start date** (default `2026-12-17`), **Length** (`25` weeks), **Roadmap hours a week** (`13` h), and **Target role**. Changing the start date automatically shifts milestone due dates while keeping scheduled task dates intact.
   - **Weekly rhythm:** Customize the Mon–Sun template tasks (e.g., DSA, Strength session, Flagship app) that populate empty weeks.
   - **Health targets:** Set targets for strength sessions, sleep, cardio minutes, and daily protein—or leave a field empty to stop tracking it.

---

## Daily & Weekly Workflow

### 1. Plan the Week (`#planner`)
- At the start of a week, click **Fill from weekly rhythm** to generate the week's tasks from your template.
- Add ad-hoc tasks with a category (`LinkedIn`, `Portfolio`, `Open source`, `Skills`, `Muscles`, `Diet`, `Sleep`, `Cardio and sports`) and planned minutes.
- Rebalance days using the **Move to…** menu, or drag and drop between columns on wide screens (`≥1400px`).
- Check the bottom summary to compare completed career minutes against your weekly target.

### 2. Execute Day-by-Day (`#today`)
- **Tasks:** Work through today's list. Completed tasks collapse into a toggleable drawer.
- **Unfinished from earlier days:** Anything left open from the past 14 days surfaces here with a one-click **Move to today** button.
- **Next checkpoint:** Displays the earliest milestone still needing completion/evidence and its due date.
- **Needs attention:** Automatically flags overdue/blocked milestones, items marked done without evidence, falling behind weekly roadmap hours, unreachable weekly strength targets, low 3+ night sleep averages, or `10+` applications with `0` recruiter screens.

### 3. Track Proof, Not Just Effort (`#career`)
- **Milestones & Interview gates:** Progress only counts items that have **both** status `Done` / `Pass` **and** text in the **Evidence** field (commit/PR link, test output, or mock problem + time taken). Checking off daily tasks records hours, not checkpoint completion.
- **Progress bar:** Compares your verified milestones + gates against the percentage of roadmap time elapsed.
- **Applications:** Step counters for `Eligible`, `Applied`, `Recruiter screen`, `Technical round`, and `Offer`.

### 4. Log Training & Recovery (`#health`)
- Log **Sleep (h)**, **Bodyweight (kg)**, **Protein (g)**, optional **Calories (kcal)**, plus dynamic rows for **Strength** (exercise, sets, reps, kg) and **Cardio and sports** (activity, minutes, km).
- View **This week** progress against your targets and **Trends, last 8 weeks** (average sleep, training volume `sets × reps × kg`, cardio minutes, and bodyweight) with expandable weekly numbers.

---

## Backups & Data Safety

- **Export regularly (`#settings` → Backup):** Browser storage can be cleared if site data is wiped. Click **Export backup** weekly—if a direct file download isn't available in your browser context, copy the generated JSON text and save it as a `.json` file.
- **Restore / Reset:** Restoring a `.json` backup or resetting to the starter plan uses a two-click confirmation button (armed for 5 seconds) to prevent accidental data loss.
