# CrossWatch tracker editor

The **CrossWatch tracker editor** lets you look inside – and carefully edit – the local tracker data that CrossWatch keeps for:
- **Watchlist**
- **History**
- **Ratings**

This is *local* CrossWatch data stored inside the container (for backups and insights).  
Editing here does **not** directly change Plex / Jellyfin / Trakt / SIMKL – it only changes the CrossWatch tracker.

You’ll find it in the CrossWatch Editor UI under the **Editor** section.

---
## When you would use the editor

Typical use cases:
- Fix a clearly wrong title, year or mapping in the tracker.
- Tweak or correct a **rating**.
- Adjust a wrong **watched_at** timestamp for a specific item.
- Remove “junk” rows that you don’t want to show up in insights.
- Import/export tracker data between CrossWatch instances.

It is not meant as a bulk editor for thousands of rows, more as a precise tool for small clean-ups or to add some movies yourself.

---
## Requirements

Before the editor shows useful data:

- You must have **CrossWatch tracker** enabled in settings.
- You must have run at least **one sync** so that tracker state and snapshots exist.

If there is no tracker data yet, the right-hand card will show a hint telling you to run a sync first.

---
## Layout overview

The editor page is split into two main parts:

- **Left side – Table**  
  The editable grid with all rows for the selected dataset.

<img alt="image" src="https://github.com/user-attachments/assets/04364cda-f93e-4c46-b8c4-b9a67e6e2050" />

- **Right side – Sidebar**  
  Filters, metrics, and basic tracker statistics.

<img  alt="image" src="https://github.com/user-attachments/assets/c22c4781-25be-429a-9358-06981adbc23b" />

### Top controls

Above the table you’ll see:

- **Filter** – free text search.
- **Status bar** – shows messages like `Loaded`, `Saving…`, or error messages.
- **Buttons**
  - **Reload** – reloads data from disk for the current kind/snapshot.
  - **Add row** – inserts a new empty row at the top.
  - **Save changes** – writes your edits into the tracker state file.

---

## Choosing what you want to edit

### Kind: Watchlist / History / Ratings

On the right side, under **Editor filters**, you can pick:

- **Watchlist**
- **History**
- **Ratings**

This controls which tracker file is being edited:

- `watchlist.json`
- `history.json`
- `ratings.json`

Changing **Kind** reloads the editor for that dataset.

### Snapshot: Latest vs older snapshots

Below **Kind** you can choose a **snapshot**:

- **Latest** – shows the current state file (live tracker data).
- A dated entry like **`2025-11-28 - 11:43`** – opens that snapshot instead.

Notes:

- Snapshots are created automatically when the tracker saves.
- Selecting a snapshot loads that snapshot into the editor, but when you **Save**, changes are written to the **current** state file for that kind, not back into the old snapshot.
- Snapshot names are based on their timestamp, but displayed in a human-friendly format.

---

## Filtering and types

### Text filter

The **Filter** box above the table searches across:

- Key
- Title
- Type
- Year
- IMDb / TMDB / Trakt IDs
- Series title (for episodes)

The table + metrics only show rows that match the filter.

### Type chips (Movies / Shows / Episodes)

In the sidebar under **Types** you can quickly filter by media type:

- **Movies**
- **Shows**
- **Episodes**

You can toggle each type on/off:

- At least **one type must stay enabled** (you can’t disable all three).
- This filter combines with the text filter.

---

## Understanding the table

The main grid has the following columns:

1. **Delete** – trashcan button to mark/unmark a row for deletion.
2. **Key**
3. **Type**
4. **Title**
5. **Year**
6. **IMDb**
7. **TMDB**
8. **Trakt**
9. **Extra** (behavior depends on Kind)

### Key (required)

- **Key** is the internal identifier used by the tracker.
- Existing rows already have a key – you usually **do not need to touch it**.
- For **new rows**, **Key is mandatory**:
  - Rows with an **empty Key are not saved**.
  - The editor will warn you if you try to save with empty-key rows.
- Choose any unique, readable key you like (for example: `custom:my-movie-1`).  
  Just avoid duplicates.

### Type (Movie / Show / Episode)

- The **Type** column is a clickable pill.
- Click it to open a small popup and choose:
  - **Movie**
  - **Show**
  - **Episode**
- The row will be highlighted differently when it is an Episode, to make them stand out.

If you clear the type, the row is still saved, but it will not be counted in the Movies/Shows/Episodes metrics and may not behave as expected in filters.

### Title and Year

- Both **Title** and **Year** are editable text fields.
- These fields affect how CrossWatch displays items in insights and other views.
- Year is optional, but recommended; it should be a 4-digit number.

### IDs: IMDb / TMDB / Trakt

- These fields map to external IDs used by providers.
- If present, CrossWatch can use them to match items across services.
- All of them are optional – do not invent IDs if you are not sure.

---

## Extra column (Ratings / History)

The **Extra** column behaves differently per Kind:

### For Ratings

- Shows a pill with the current rating, e.g. **`7/10`**.
- Click it to open a **rating picker**:
  - Choose a rating from **1–10** using neon pills.
  - Or use **Clear** to remove the rating.
- The editor then updates the tracker so that rating is used on the next sync/insight.

### For History

- Shows a pill with the **watched_at** timestamp in a readable format, e.g.  
  `2023-09-17 18:48`.
- Click it to open a **date/time picker**:
  - Use the date field for the calendar.
  - Use the time field (hours:minutes) for the time.
  - The editor converts this back into the exact ISO format the tracker expects.
- Use **Clear** to remove the timestamp altogether.

### For Watchlist

- The Extra column is disabled (there is no special field to edit here).

---

## Sorting

You can sort the table by clicking the sortable column headers:

- **Key**
- **Type**
- **Title**
- **Extra**

Behavior:

- First click → sort **ascending**.
- Second click on the same header → sort **descending**.
- `Extra` sorting:
  - For **Ratings**: sorts by numeric rating (1–10).
  - For **History**: sorts by watched_at timestamp.
  - For **Watchlist**: sorting by Extra has no effect.

Sorting applies on top of your current filters and type chips.

---

## Deleting rows

- Use the **trashcan button** on the left of a row to mark/unmark it as deleted.
- Deleted rows appear dimmed and struck through.
- They are only removed from the tracker when you **Save changes**.
- If you change your mind before saving, click the trashcan again to undo.

---

## State metrics and tracker info

On the right-hand **State** card you’ll see live metrics:

- **Total rows**
- **Rows visible** (after filters)
- **Movies / Shows / Episodes** counts
- **State files** (how many tracker state files exist)
- **Snapshots** (how many snapshots exist)

If CrossWatch tracker has never run, you’ll see a hint telling you that no tracker data was found and that you should run a sync with tracker enabled.

---

## Saving changes

When you click **Save changes**:

1. The editor:
   - Validates keys.
   - Collects all non-deleted rows into a new `items` object.
2. A new **snapshot** is created automatically (if snapshotting is enabled).
3. The current state file for the selected **Kind** is overwritten with your edited version.

Notes:

- Rows with **no Key** are ignored and will not be saved.
- The status chip will show `Saving…` and then `Saved` or an error message.
- If something fails, the editor shows an error text in the status bar; your unsaved edits remain in the UI.

---

## Download and import (backup & restore)

The editor also includes simple import/export tools to move tracker data around or create backups.

### Download all tracker data (ZIP)

- Use the **Download** action in the editor to export everything as a `.zip` file.
- The ZIP contains:
  - Current state files: `watchlist.json`, `history.json`, `ratings.json`
  - All tracker snapshots under `snapshots/`

You can store this ZIP as a backup or move it to another CrossWatch instance.

### Import JSON or ZIP

You can import:

- A **ZIP** created by the editor export:
  - State files and snapshots are restored into the tracker folder.
  - Existing files with the same name are overwritten.
- A single **JSON** file:
  - If named `watchlist.json`, `history.json`, or `ratings.json`:
    - It is treated as a **state file** for that kind.
  - If named like `YYYYMMDDTHHMMSSZ-watchlist.json` (or history/ratings):
    - It is treated as a **snapshot** file for that kind.

On import:

- The editor shows a toast summarizing what happened, for example:  
  `Imported 5 files, 3 state files, 12 snapshots (2 overwritten)`
- The editor automatically:
  - Refreshes tracker counts.
  - Reloads the snapshot list.
  - Reloads the current table for the selected Kind.

If the file is not valid JSON / ZIP or cannot be mapped to a tracker type, an understandable error message is shown.

---

## Local UI memory

The editor remembers some of your choices per browser, such as:

- Last selected **Kind**
- Last selected **Snapshot**
- Active **type chips** (Movies/Shows/Episodes)
- Current **sort column and direction**
- Last used **filter text**

So when you return to the editor in the same browser, you continue where you left off.

---

## Safety notes

- The editor only touches **CrossWatch tracker data**, not your real media libraries.
- It is still possible to break tracker entries if you remove crucial information (e.g. keys or IDs) – this can affect matching in insights and future sync runs.
- If you get into trouble, you can:
  - Restore from a previous snapshot.
  - Import a ZIP backup you downloaded earlier.
  - Or let CrossWatch rebuild fresh tracker state via sync (once real providers are correct).

Use the editor as a careful, “advanced user” tool: great for fixing corner cases, but not a replacement for normal provider settings or your media server libraries.
