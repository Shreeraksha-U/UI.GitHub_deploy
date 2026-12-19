Task Manager app built with HTML, CSS, JavaScript

Features include: • Filter tasks

• Progress Bar to track how many tasks are done

• Set Priority according to importance - Low, Medium, High

• Due Dates for the tasks

• Tasks Status - Active, Completed & All

• Dark/Light Theme

GitHub live deployment at Pages https://shreeraksha-u.github.io/UI.GitHub_deploy

# To-Do List

A simple, fast to-do list that runs entirely in the browser. It is built with plain HTML, CSS and JavaScript, with no frameworks, no build step and no dependencies. Your tasks are saved in your browser, so they are still there when you come back.

**Live site:** https://shreeraksha-u.github.io/UI.GitHub_deploy/

## Features

**Managing tasks**
- Add a task with the Add button or by pressing Enter
- Tick a task off by clicking it, and click again to undo
- Edit a task's text, due date and priority in place
- Delete a task, with an **Undo** option for 8 seconds
- Duplicate and empty tasks are blocked (duplicates are checked ignoring upper and lower case)

**Organising**
- **Due dates:** tasks show "Due 3 Nov", "Due today" or a red "Overdue" label
- **Priority:** Low, Medium and High, shown as coloured tags
- **Filters:** All, Active and Completed
- **Search:** type to show only matching tasks
- **Drag and drop** to reorder tasks (or use the keyboard, see below)
- **Clear completed** and **Clear all** buttons

**Tracking progress**
- A counter showing completed and total tasks, for example `2/5`
- A progress bar with a percentage

**Comfort**
- Dark mode, which remembers your choice and follows your device setting the first time
- Works on phones and desktops
- Keyboard and screen reader friendly

## Undo delete

Deleting a task (or using Clear completed or Clear all) shows a message at the bottom of the screen with an **Undo** button.

- Undo puts the task back in its original position, with all its details
- Press **Ctrl + Z** (or **Cmd + Z** on Mac) to undo as well
- Deleting several things in a row lets you undo them one at a time, most recent first
- After 8 seconds the message goes away and the delete becomes final. The timer pauses while you hover over the message
- Refreshing the page also makes a delete final

## Keyboard shortcuts

| Keys | What it does |
| --- | --- |
| Enter (in the task box) | Add the task |
| Tab | Move between tasks and buttons |
| Enter or Space (on a focused task) | Mark it done or not done |
| Alt + Up / Alt + Down (on a focused task) | Move the task up or down |
| Enter (while editing) | Save the changes |
| Esc (while editing) | Cancel the changes |
| Ctrl / Cmd + Z | Undo the last delete |

## Running it locally

There is nothing to install. Download or clone the repo, then either:

- Open `index.html` in your browser, or
- Start a small local server from the project folder and open the address it prints:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying with GitHub Pages

This site is static, so GitHub Pages can host it directly with no Actions workflow needed.

1. Push your files to the `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder.
4. Save. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

Every push to `main` after that redeploys the site automatically. You can watch each deploy under the **Actions** tab, where it appears as "pages build and deployment". If a change doesn't show up, do a hard refresh (Ctrl + Shift + R).

## Project structure

```
.
├── index.html   # Page structure
├── style.css    # Styling, including the light and dark themes
├── script.js    # All the app logic
├── images/      # Icons used by the app
└── README.md
```

## How your data is stored

Everything is saved in your browser's `localStorage`:

| Key | Contents |
| --- | --- |
| `tasks` | Your task list (text, done state, due date, priority and order) as JSON |
| `theme` | `light` or `dark` |

A few things to know:

- Data stays on your device. There is no server and no account.
- Tasks are per browser and per device, so they don't sync between your phone and your laptop.
- Clearing your browser's site data will remove your tasks.
- Tasks saved by older versions of this app (stored under the key `data`) are converted automatically the first time you open the new version.

## Built with

- HTML5
- CSS3, using custom properties for theming
- Vanilla JavaScript
- The HTML5 drag and drop API
- The Web Storage API (`localStorage`)

## Ideas for the future

- Categories or tags
- Browser notifications for tasks that are due
- Export and import tasks as a JSON file