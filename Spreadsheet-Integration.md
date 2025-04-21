# TWRA Spreadsheet Integration

This document explains how the TWRA addon integrates with Google Sheets to import raid assignments.

For a regular import flow. Go into the spreadsheet wait for the TWRA menu to appear and select which sheet you want to import. The script will generate a string that you can copy and paste into the TWRA import field in the game. (Options)

![Sheet](images/Sheet.png)
![String](images/string.png)

## Spreadsheet Setup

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
|||||||

## Google Apps Scripts

The two javascript files in docs/scripts are used to generate the import string for TWRA. TWRA_Spreadsheet is the main script that handles the generation of the import string and makes some functions available while the second TWRA_Menu adds a menu item for creating strings.

The functions do not update when the source data is altered and the menu item was deemed necesarry to avoid confusing behaviour.

The GENERATE_TWRA is the main function to generate an import string from a sheet using the layout described above.:

#### Usage Examples:
- `=GENERATE_TWRA("Spider Wing")` - Generate import string for a single sheet
- `=GENERATE_TWRA("Spider Wing", "Plague Wing")` - Generate for multiple sheets
- `=GENERATE_TWRA("Spider Wing", true, true))` - Uses abbreviations, a more compact string will be generated. Highly recommended for large imports.


## Usage Guide

~~1. **Setup Spreadsheet**:~~
   ~~- Create sheets for each raid wing or encounter group~~
   ~~- Follow the section organization format described above~~
   ~~- Use formulas for raid icons~~

~~2. **Generate Import String**:~~
   ~~- In a cell, use `=GENERATE_TWRA("Sheet Name")` ~~
   ~~- For multiple sections: `=GENERATE_TWRA("Sheet1", "Sheet2", "Sheet3")`~~
   ~~- Copy the resulting Base64 string~~

~~3. **Import in Game**:~~
   ~~- Open TWRA options~~
   ~~- Paste the Base64 string in the import field~~
   ~~- Click Import~~

Import the provided excel into a google sheet and use the menu item TWRA to generate import strings from known sheet names. Update TWRA_Menu if you need to use other sheets.

## Data Structure

TWRA uses a structured Lua table format for raid assignments with the following hierarchy:

```lua
TWRA_ImportString = {
    ["data"] = {
        [1] = {
            ["Section Name"] = {"Patchwerk Golems"},
            ["Section Metadata"] = {
                ["GUID"] = {                    -- GUID for mobs marked skull that relates to this section
                    [1] = "0xF1300024EC273023",
                }, 
                ["Note"] = {                   -- Any additional notes or comments
                    [1] = "Patchwerk Golems warstomp doesn't hurt player immune to stun",
                    [2] = "If all four can be burned down within ~25s there's no need to spread" 
                },
                ["Tank Columns"] = {            -- Columns that contain tank assignments
                    [1] = 3,
                    [2] = 4,
                },
                ["Group Rows"] = {              -- Rows that contain group assignments
                    [1] = 5,
                    [2] = 6,
                },
                ["Warnings"] = {                -- Any warnings or important information
                    [1] = "Melee use [Free Action Potion]",
                },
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
                    [2] = "Boss Name",
                    [3] = "Tank Player",
                    [4] = "Healer Player",
                    -- Additional assignments
                },
            -- Additional rows
            },
            ["Section Rows"] = {
                [1] = {
                    [1] = "Skull",
                    [2] = "Boss Name",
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
- **Section Name**: Represents an encounter, boss, or logical group of assignments
- **Section Header**: Column titles defining the role or purpose of each column
- **Section Rows**: Individual assignments with icons, targets, and player assignments
- **Section Metadata**: Contains notes, warnings, and GUIDs for the section and additional metadata
