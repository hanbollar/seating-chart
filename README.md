# Seating Chart

A local HTML app for managing event seating arrangements with drag-and-drop functionality. Reads and writes directly to an ODS spreadsheet file.

## Requirements

- **Browser**: Chrome or Edge (required for local file access)
- **File format**: ODS (OpenDocument Spreadsheet)

## ODS File Setup

Your ODS file needs two sheets:

### Sheet 1: "Seating" (people)

| first name | last name | Person Labeling | Table Number |
|------------|-----------|-----------------|--------------|
| John       | Smith     | VIP, Speaker    | 3            |
| Jane       | Doe       | Staff           |              |
| Bob        | Wilson    | Guest           | 5            |

- **first name**: Person's first name
- **last name**: Person's last name
- **Person Labeling**: Comma-separated tags (e.g., "VIP, Speaker")
- **Table Number**: 0-11, or leave empty for unassigned

### Sheet 2: "tables" (positions)

This sheet is auto-generated when you save. It stores table positions:

| Table Location | x   | y   |
|----------------|-----|-----|
| 0              | 200 | 200 |
| 1              | 500 | 180 |
| ...            | ... | ... |

## How to Use

### Opening the App

1. Open `seating-chart.html` in Chrome or Edge
2. Click **"Open ODS File"**
3. Select your ODS file
4. Grant read/write permission when prompted

### Moving Tables

- Click and drag any table circle to reposition it
- Arrange tables to match your venue layout

### Assigning People to Tables

- **From Unassigned**: Drag a name from the sidebar to a table
- **Between Tables**: Click and hold a name, drag to another table, release
- **To Unassigned**: Drag a name to the "Unassigned" area in the sidebar

When dragging:
- The dragged card turns orange
- All tables show a green dashed border indicating drop zones

### Zooming

- **Buttons**: Use +/- buttons in the toolbar
- **Keyboard + Mouse**: Ctrl+scroll (or Cmd+scroll on Mac)
- **Reset**: Click "Reset" to return to 100%

### Saving

- **Auto-save**: Changes save automatically every 5 seconds
- **Manual save**: Click "Save Now" for immediate save
- **Reload**: Click "Reload from File" to discard changes and reload

## Table Colors

Tables change color based on guest count:

| Color | Count | Status |
|-------|-------|--------|
| Red   | 10+   | Over capacity |
| Green | 7-9   | Good |
| Blue  | 0-6   | Under capacity |

## Person Labels

Tags in the "Person Labeling" column are displayed as colored badges. Each unique tag gets its own color, shown in the sidebar legend.

Multiple tags should be comma-separated: `VIP, Speaker, Dietary`

## Tips

- Tables 0-11 are always shown, even if empty
- The app remembers table positions between sessions (saved in the "tables" sheet)
- Column names are case-insensitive ("First Name" = "first name")
- Keep the ODS file closed in other apps while using the seating chart to avoid conflicts
