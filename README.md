# WP Admin Menu Control

A WordPress plugin for controlling the visibility of admin interface elements for individual users. The plugin allows an administrator to hide left-side menu items, submenus, and top `Admin Bar` elements, while storing these settings separately for each user.

## Purpose

The plugin is designed for cases where a WordPress administrator wants to simplify or restrict the admin panel for other users without changing their roles. The core idea is simple: the administrator sees the full interface, while selected menu and top bar elements can be hidden for other users.

## Key Features

- shows a dedicated management page for the administrator only;
- displays a list of all site users;
- opens personal menu settings for a specific user;
- allows hiding main items in the left admin menu;
- allows hiding submenus of individual sections;
- automatically checks and disables child items if the entire parent item is hidden;
- allows hiding top `Admin Bar` elements by their ID;
- supports saving a comment for each ID in the top bar list;
- allows editing and deleting individual IDs;
- includes a menu settings reset and a separate reset for the ID list;
- separately removes a set of WPBakery items (`vc-general`, `vc-welcome`, `vc-about`, `vc-usage`, `wpb_vc_settings`, `vc-settings`);
- remembers the active tab and the state of the information box via `localStorage`.

## How It Works

There are several key stages in the plugin's final logic:

1. On `admin_head`, the plugin stores the global `$menu` and `$submenu` arrays so it can work with a stable copy of the menu.
2. On `admin_menu`, it adds a dedicated `Edit menu items` page for the administrator.
3. On that page, the administrator sees the user list and opens the settings for a specific account.
4. The settings page has two tabs:
   - `Left admin sidebar` for hiding items in the left menu;
   - `Top admin bar` for hiding top bar elements by ID.
5. Selected values are saved in `user_meta`:
   - `amc_hidden_menu_items`
   - `amc_hidden_ids`
6. For non-administrators, the plugin calls `remove_menu_page()` and `remove_submenu_page()` on a late `admin_menu` hook for hidden items.
7. For the top bar, it calls `remove_node()` on `admin_bar_menu` for each saved ID.

## Data Stored by the Plugin

- `amc_hidden_menu_items`:
  a list of hidden menu items;
  format:
  - main menu: `slug`
  - submenu: `parent_slug|child_slug`
- `amc_hidden_ids`:
  an associative array in the format `admin_bar_id => comment`

## Administrator Interface

### 1. User List

The table contains:

- `ID`
- `Name`
- `Email`
- `Role`
- an `Edit permissions` button

For users with the `administrator` role, the edit button is disabled. In other words, the plugin intentionally does not allow editing restrictions for administrators.

### 2. Left Menu Settings

This tab displays:

- main menu items;
- submenu items for each available menu;
- the slug of each item;
- the element type: `Main menu` or `Submenu`.

Notes:

- `Dashboard` (`index.php`) is shown, but cannot be hidden;
- separators are skipped;
- if a main item is hidden, its child checkboxes are automatically checked and disabled;
- after saving, the settings are applied to the specific user.

### 3. Top Admin Bar Settings

In this tab you can:

- enter an element ID;
- add a comment;
- save the ID;
- edit a saved record;
- delete one record;
- clear the entire ID list.

Both formats are supported:

- `wp-admin-bar-site-name`
- `site-name`

The plugin normalizes the `wp-admin-bar-` prefix itself before calling `remove_node()`.

## Limitations and Important Notes

- the plugin works only at the individual user level, not by role;
- administrators cannot be edited;
- the current final version of the code no longer blocks direct access to hidden pages via URL;
- the plugin hides interface elements, but does not replace a full WordPress access control system;
- the list of `Admin Bar` elements must be known manually by ID;
- the final build does not include separate `nonce` values for POST forms;
- `uninstall.php` clears only `amc_hidden_menu_items`, but does not remove `amc_hidden_ids`;
- in archive `3.1`, the plugin file still has the header `Version: 3.0`, so there is a mismatch between the archive name and the internal version number;
- the interface and texts are mixed: English in the UI, partly Norwegian in the information block, and internal code comments in Ukrainian/English.

## Version History

The history below was reconstructed by analyzing all archives in the project:

- `wp-admin-menu-control 1.16!.zip`
- `wp-admin-menu-control 2.3!.zip`
- `wp-admin-menu-control 2.6!.zip`
- `wp-admin-menu-control 2.11!.zip`
- `wp-admin-menu-control 2.19!.zip`
- `wp-admin-menu-control 2.26!.zip`
- `wp-admin-menu-control 3.0!.zip`
- `wp-admin-menu-control 3.1.zip`

### Short Changelog

| Version | What's New |
| --- | --- |
| 1.16 | Basic left menu management |
| 2.3 | Two tabs, groundwork for ID support |
| 2.6 | Hiding `Admin Bar` items by ID |
| 2.11 | Comments for IDs, form improvements |
| 2.19 | Username in header, comments in table |
| 2.26 | Infobox, ID editing, later menu capture |
| 3.0 | Removed direct URL access blocking |
| 3.1 | Added `README.txt`, no PHP code changes |

### Version Details

#### 1.16

The initial working version. It already includes:

- a management page for the administrator;
- a user list;
- selection of hidden menu and submenu items;
- application of hiding rules for non-administrators;
- basic data cleanup on uninstall.

#### 2.3

A two-tab interface appears. The second tab is still empty, but the architecture for managing elements by ID is already in place.

#### 2.6

The `Hide id element` tab is actually added:

- saving an ID list;
- deleting one ID or clearing the entire list;
- hiding `Admin Bar` nodes through `admin_bar_menu`.

#### 2.11

The UI is improved and comment support is prepared:

- a comment text field in the ID form;
- an updated records table;
- more visible reset buttons.

At this stage, the comment was not yet fully output in the stored data.

#### 2.19

The plugin becomes more convenient to use:

- the page header shows `user_login`, not just the ID;
- the tabs are renamed to clearer labels;
- `amc_hidden_ids` switches to the `ID => comment` format;
- comments are displayed in the table;
- direct access blocking for hidden pages is refined.

#### 2.26

The largest functional update:

- `amc_capture_menu` runs with `PHP_INT_MAX` to capture menus more reliably;
- an information block describing plugin capabilities is added;
- the infobox can be closed, and its state is stored in `localStorage`;
- editing for already saved IDs is added;
- the styling of tables and headings is updated;
- the plugin is documented as also blocking direct access to hidden pages.

#### 3.0

Functionally, this is a simplification of security/behavior:

- the `amc_block_direct_access()` function is removed completely;
- as a result, hidden items are no longer blocked on direct URL access;
- the information block is updated to match the new logic.

#### 3.1

The ZIP includes a `README.txt` file noting the removed direct access blocking and the updated information block. The `wp-admin-menu-control.php` file itself is effectively identical to archive `3.0`, and its header still says `Version: 3.0`.

## Project Structure

Current archive set:

```text
.
├── assets/
├── wp-admin-menu-control 1.16!.zip
├── wp-admin-menu-control 2.3!.zip
├── wp-admin-menu-control 2.6!.zip
├── wp-admin-menu-control 2.11!.zip
├── wp-admin-menu-control 2.19!.zip
├── wp-admin-menu-control 2.26!.zip
├── wp-admin-menu-control 3.0!.zip
└── wp-admin-menu-control 3.1.zip
```

Typical structure of each archive:

```text
wp-admin-menu-control/
├── wp-admin-menu-control.php
├── uninstall.php
└── README.txt   # only in archive 3.1
```

## Files and Their Role

- `wp-admin-menu-control.php`:
  the main plugin logic, page UI, form handling, and WordPress hooks.
- `uninstall.php`:
  partial cleanup of user meta when uninstalling the plugin.
- `README.txt`:
  present only in `3.1`, briefly explains the latest changes.

## Screenshots

Prepared placeholders are left for images from the `./assets` folder.

### General View of the User List

![User list](./assets/screen-1.png)

### Left Menu Settings

![Left menu settings](./assets/screen-2.png)

### Top Admin Bar Settings

![Top admin bar settings](./assets/screen-3.png)

### Final Result

![Information block](./assets/screen-4.png)

## Conclusion

`WP Admin Menu Control` is a compact custom WordPress plugin for per-user hiding of parts of the admin interface. Its main strengths are simplicity, per-user operation, and support for both the left menu and the top `Admin Bar`. Its main limitations are the lack of real access control in recent versions, partial data cleanup on uninstall, and a few local technical inconsistencies between the archives.
