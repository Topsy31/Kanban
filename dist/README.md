# Kanban Board

A beautiful, drag-and-drop Kanban board that runs entirely in your browser. No installation required - just open `index.html` and start managing your tasks!

## Features

- **Three Workflow Columns** - Plan, Underway, and Complete stages for tracking progress
- **Drag & Drop** - Move tasks between columns with intuitive drag and drop
- **Task Details** - Track owner, start date, completion date, and notes for each task
- **Auto-Date Population** - Dates automatically set when moving tasks (editable)
- **Multiple Themes** - Choose from 4 beautiful themes: Architectural Blueprint, Fun & Vibrant, Traditional, and Dark Mode
- **Gantt Integration** - Compatible with Gantt Chart Editor JSON format
- **Save/Load Projects** - Export and import your projects as JSON files
- **Auto-Save** - Your work is automatically saved to your browser's local storage
- **Works Offline** - All dependencies are bundled locally

## Getting Started

1. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge)
2. Add tasks using the form at the top
3. Drag tasks between columns to track progress
4. Click any task to expand and edit details
5. Save your project to a JSON file for backup

## File Structure

```
kanban-board/
├── index.html      # Main application file
├── styles.css      # Application styles and themes
├── fonts.css       # Font definitions
├── lib/            # JavaScript libraries
│   ├── react.production.min.js
│   ├── react-dom.production.min.js
│   ├── babel.min.js
│   └── tailwind.min.js
└── README.md       # This file
```

## Integration with Gantt Chart

The Kanban Board uses the same JSON format as the Gantt Chart Editor:

- **Open Gantt files**: Import JSON files from the Gantt Chart Editor - all tasks appear in the "Plan" column
- **Save for Gantt**: Saved files can be opened in the Gantt Chart Editor (Kanban-specific data is preserved but ignored)
- **Shared data**: Task name, duration, and dependencies work in both tools

## Task Fields

Each task can track:
- **Task Name** - Description of the work
- **Duration** - Estimated time in days
- **Owner** - Person responsible for the task
- **Started Date** - When work began (auto-set when moved to Underway)
- **Completed Date** - When work finished (auto-set when moved to Complete)
- **Notes** - Progress updates, blockers, or any other information

## Tips

- **Quick Add**: Press Enter after typing a task name to quickly add it
- **Keyboard Navigation**: Press Escape to close an expanded task
- **Delete Tasks**: Click a task to expand it, then use the Delete button
- **Edit Dates**: All dates can be manually edited if the auto-populated date isn't correct

## Browser Support

Works in all modern browsers:
- Google Chrome (recommended)
- Mozilla Firefox
- Microsoft Edge
- Apple Safari

## License

This software is licensed for personal and commercial use.
Redistribution of the source code is not permitted.

---

Thank you for your purchase! If you have any questions or feedback, please reach out: mark@emsity.com
