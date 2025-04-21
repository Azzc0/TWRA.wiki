# Google Sheet# TWRA Spreadsheet Integration

This document explains how the TWRA addon integrates with Google Sheets to import raid assignments.

## Table of Contents
1. [Data Structure](#data-structure)
2. [Spreadsheet Setup](#spreadsheet-setup)
3. [Google Apps Script Functions](#google-apps-script-functions)
4. [Usage Guide](#usage-guide)
5. [Optimization Options](#optimization-options)
6. [Data Processing](#data-processing)
7. [Troubleshooting](#troubleshooting)

## Data Structure

TWRA uses a structured Lua table format for raid assignments with the following hierarchy:

```lua
TWRA_ImportString = {
  ["data"] = {
    [1] = {
      ["Section Metadata"] = {
        ["Name"] = "Patchwerk Golems",
        ["Notes"] = {                   -- Any additional notes or comments
          [1] = "Patchwerk Golems warstomp doesn't hurt player immune to stun",
          [2] = "If all four can be burned down within ~25s there's no need to spread" 
        },
        ["Warnings"] = {                -- Any warnings or important information
          [1] = "Melee use [Free Action Potion]",
        }
        ["GUID"] = {                    -- GUID for mobs marked skull that relates to this section
          [1] "Unique identifier for the encounter",
        }
      },
      ["Section Header"] = {
        [1] = "Icon",
        [2] = "Target",
        [3] = "Tank",
        [4] = "Healer",
        -- Additional headers as needed
      },
      ["Section Rows"] = {
        [1] = {
          [1] = "Skull",
          [2] = "Patchwerk Golem",
          [3] = "Tank Player",
          [4] = "Healer Player",
          -- Additional assignments
        },
        -- Additional rows
      }
    },
    -- Additional sections
  }
}
```

### Key Components:
- **Section**:  Represents an encounter, boss, or logical group of assignments
- **Section Metadata**: Contains name, notes, warnings and GUIDs for the section.
- **Section Header**: Column titles defining the role or purpose of each column
- **Section Rows**: Individual assignments with icons, targets, and player assignments

## Spreadsheet Setup
The javascript code in the TWRA Google Sheets integration is designed to work with a specific structure in your spreadsheet. This ensures that the data can be easily parsed and imported into the TWRA addon.


### Structure
1. **Section Organization**:
   - Row 1: Empty in column A, section name in column B
   - Row 2: Empty (spacer)
   - Row 3: Header row with column descriptions
   - Row 4+: Data rows with assignments
   - Empty row separating sections

2. **Icon Handling**:
   - Icon cells use formulas like `=Skull` referencing named cells with icons
   - Use dropdown validation to ensure consistent icon names

### Example Layout

| A | B | C | D | E | F |
|---|---|---|---|---|---|
|   | **Spider Wing** |   |   |   |   |
|   |   |   |   |   |   |
| Icon | Target | Tank | Heal | Heal  | DPS |
| =Skull | Anub'Rekhan | MainTank | Heal1 | Healer2 | DPS1 |
| =Cross | Scarabs | OffTank | Heal2  |  | DPS2 |

## Google Apps Script Functions

The scripts in the TWRA Google Sheets integration provide functionality to generate and encode import strings for the TWRA addon. Look for the extra menu item "TWRA" in your Google Sheets to access these functions. The sections are hardcoded and if you need to add additional sheets you'll have to modify TWRA_Spreadsheet.js

### GENERATE_TWRA Function

Besides using the TWRA menu you can create import strings directly in your spreadsheet using the `GENERATE_TWRA` function. This function generates a Base64 encoded import string for the specified sheets.

`=GENERATE_TWRA("Spider Wing", true, true))` - Uses abbreviations, a more compact string will be generated


## Usage Guide

1. **Setup Spreadsheet**:
   - Create sheets for each raid wing or encounter group
   - Follow the section organization format described above
   - Use formulas for raid icons

2. **Generate Import String**:
   - In a cell, use `=GENERATE_TWRA("Sheet Name", True, True)` 
   - For multiple sections: `=GENERATE_TWRA("Sheet1", "Sheet2", "Sheet3", True, True)`
   - Copy the resulting Base64 string

3. **Import in Game**:
   - Open TWRA options
   - Paste the Base64 string in the import field
   - Click Import

## Optimization Options

To improve import performance, two approaches are recommended:

### 1. Compact Encoding Option

Add a compact option to GENERATE_TWRA to produce smaller Base64 strings:

```js
/**
 * Generate a compact import string with minimal whitespace
 * @param {String} sheetName - Sheet to include
 * @return {String} - Compact Base64 encoded string
 * @customfunction
 */
function GENERATE_TWRA_COMPACT(sheetName) {
  // Use the same logic as GENERATE_TWRA but omit all unnecessary whitespace
  // Example implementation in the Apps Script section
}
```

Usage: `=GENERATE_TWRA_COMPACT("Spider Wing")`