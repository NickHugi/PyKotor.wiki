# TSLPatcher TLKList Syntax Documentation

## Overview

The `[TLKList]` section in TSLPatcher's changes.ini file enables you to modify TLK (Talk Table) files used throughout KotOR. TLK files store all in-game text strings and their associated voiceover sound references. The most important TLK file is `dialog.tlk`, which contains all dialog, item descriptions, conversations, and other text displayed in the game.

TSLPatcher was designed by Stoffe with an **append-only philosophy** for TLK modifications. This design maximizes mod compatibility by non-destructively adding new entries to the end of `dialog.tlk`, allowing multiple mods to safely coexist without conflicts.

## Glossary

- **TLK (Talk Table)**: Binary file format storing text strings and voiceover references. The primary file is `dialog.tlk`.

- **StringRef (StrRef)**: A numeric identifier/index for an entry in a TLK file. StringRefs start at 0 and increment sequentially. Example: StringRef 12345 refers to the 12346th entry in a TLK file.

- **Key**: The left side of the `=` symbol in an INI entry. In `[TLKList]`, keys like `StrRef0`, `StrRef1`, or `AppendFile0` are primarily arbitrary identifiers used to satisfy INI format requirements.

- **Value**: The right side of the `=` symbol in an INI entry. In `[TLKList]`, values specify the actual functional parameters (e.g., which StrRef index to read from `append.tlk`).

- **Token**: A placeholder like `StrRef0` or `StrRef42004` that gets replaced with an actual StringRef during patching. Tokens are dynamically created from the **value** (right side), not the key (left side).

- **Append**: Non-destructive operation that adds new entries to the end of `dialog.tlk`. This is TSLPatcher's primary and recommended method.

- **Replace**: Destructive operation that overwrites existing entries in `dialog.tlk`. **Should ONLY be used for fixing grammar, spelling, or typographical errors in existing game content.** See [Replace Functionality Warning](#replace-functionality-warning) for details.

- **append.tlk**: Default source file containing new strings to append. Located in `tslpatchdata` folder.

- **dialog.tlk**: The game's main TLK file containing all in-game text. Modified files are written to the game's override or root directory.

## Table of Contents

- [Glossary](#glossary)
- [Replace Functionality Warning](#replace-functionality-warning)
- [Basic Structure](#basic-structure)
- [Configuration Keys](#configuration-keys)
- [Entry Syntax](#entry-syntax)
  - [StrRef Entries](#strref-entries)
  - [AppendFile Syntax](#appendfile-syntax)
- [Memory System](#memory-system)
- [Processing Order](#processing-order)
- [File Structure](#file-structure)
- [Complete Examples](#complete-examples)
- [Common Use Cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Reference](#reference)

## Replace Functionality Warning

⚠️ **CRITICAL: Replace functionality should ONLY be used for fixing grammar, spelling, or typographical errors in existing game content.**

TSLPatcher was designed by Stoffe to be **append-only** for TLK modifications. The original TSLPatcher exclusively appended new entries to the end of `dialog.tlk` and never replaced existing entries. This design was intentional to maximize mod compatibility:

### Why Replace Should Be Avoided for New Content

- **Breaks mod compatibility**: If two mods replace the same stringref, they conflict irreconcilably
- **Destroys vanilla content**: Replaces original game text permanently, making it impossible to restore
- **Prevents mod stacking**: Can't safely use multiple mods that replace different entries simultaneously
- **Defeats TSLPatcher's design**: The tool was specifically designed for non-destructive appending to avoid conflicts

### Why Append Works Better

- **Non-destructive**: Appending preserves all existing game text, preventing conflicts between mods
- **Dynamic indexing**: Uses tokens (`StrRef#`) to handle variable stringref assignments without hard-coding indices
- **Mod stacking**: Multiple mods can safely add entries without interfering with each other
- **Compatibility**: Avoids the need to distribute full `dialog.tlk` files (10+ MB), reducing mod size

### Acceptable Uses of Replace

- ✅ Fixing typos in base game text (e.g., "teh" → "the")
- ✅ Correcting grammar mistakes in vanilla content
- ✅ Fixing broken or corrupted entries
- ✅ Community patch projects (like K1CP) that systematically fix errors

### When NOT to Use Replace

- ❌ Adding new content (use AppendFile or StrRef syntax instead)
- ❌ Modifying existing text for flavor/preference
- ❌ Any scenario where append would work

**For all new content, always use the append-based syntaxes described in [Entry Syntax](#entry-syntax).**

## Basic Structure

```ini
[TLKList]
!DefaultDestination=.
!DefaultSourceFolder=.
!SourceFile=append.tlk
!SourceFileF=appendf.tlk

; Append new entries
StrRef0=0
StrRef1=1

; Append from custom file (Useful if you have a LOT of TLK entries and want to organize within multiple TLK files)
AppendFile0=custom_entries.tlk

[custom_entries.tlk]
0=10
1=11
```

**Key Points:**

- **Keys (left side)**: `StrRef0`, `StrRef1`, `AppendFile0` - These are arbitrary identifiers
- **Values (right side)**: `0`, `1`, `10`, `11` - These specify which StrRef indices to read from source files
- All examples use **append** operations - the recommended approach

## Configuration Keys

### `!DefaultDestination`

- **Type**: String (path)
- **Default**: `.` (kotor game installation path root)
- **Description**: Default destination folder for TLK files when not overridden
- **Example**: `!DefaultDestination=override`

### `!DefaultSourceFolder`

- **Type**: String (path)
- **Default**: `.` (tslpatchdata folder)
- **Description**: Default folder to search for TLK source files (e.g., `append.tlk`). This is a relative path from `mod_path`, which is typically the `tslpatchdata` folder (the parent directory of the `changes.ini` file). The default value `.` refers to the `tslpatchdata` folder itself.
- **Path Resolution**: Files are resolved as `mod_path / !DefaultSourceFolder / filename`. When `mod_path = "C:/Mod/tslpatchdata"`:
  - `!DefaultSourceFolder=.` resolves to e.g. `"C:/Mod/tslpatchdata"`
  - `!DefaultSourceFolder=tlk_files` resolves to e.g. `"C:/Mod/tslpatchdata/tlk_files"`
- **Example**: `!DefaultSourceFolder=.` (default, refers to tslpatchdata folder)

### `!SourceFile`

- **Type**: String (filename)
- **Default**: `append.tlk`
- **Description**: Name of the TLK file to use when appending entries via StrRef syntax
- **Example**: `!SourceFile=my_strings.tlk`

### `!SourceFileF`

- **Type**: String (filename)
- **Default**: `appendf.tlk`
- **Description**: Name of the TLK file to use for feminine/non-English localized versions (exclusively KotOR1 Polish)
- **Note**: Must have exactly the same number of entries as `!SourceFile`, text/sound at each index maps directly.
- **Example**: `!SourceFileF=my_strings_f.tlk`

### Unsupported Keys

The following keys are **NOT** supported in `[TLKList]`:

- `!ReplaceFile` - Not applicable to TLK files
- `!OverrideType` - Not applicable to TLK files

## Entry Syntax

The `[TLKList]` section supports two primary entry syntax patterns, both using **append** operations:

1. **StrRef Entries** - Append from the default source file (`append.tlk`)
2. **AppendFile Syntax** - Append from custom TLK files with flexible mappings

### Understanding Key vs Value

**Critical Understanding**: In INI files, entries follow the format `key=value`.

- **Key (left side of `=`)** - In `[TLKList]`, keys like `StrRef0`, `StrRef42004`, or `AppendFile0` are primarily **arbitrary identifiers** used to satisfy INI format requirements. TSLPatcher ignores the specific key value for token creation.

- **Value (right side of `=`)** - This is the **actual functional parameter**. For StrRef entries, the value specifies which StrRef index to read from `append.tlk`. The token name is dynamically created from this value.

**Example Breakdown:**

```ini
StrRef42004=0
```

- **Key**: `StrRef42004` (arbitrary - ignored by TSLPatcher)
- **Value**: `0` (functional - specifies reading entry 0 from `append.tlk`)
- **Result**: Token created is `StrRef0` (from the **value**, not the key)
- **Action**: Entry 0 from `append.tlk` is appended to `dialog.tlk`, creating a new stringref

### StrRef Entries

**Purpose**: Append new entries to `dialog.tlk` from the default source file (`append.tlk`)

**Syntax**:

```ini
StrRef<arbitrary_key>=<source_index>
```

**Parameters**:

- **Key (left side)**: `<arbitrary_key>` - An arbitrary identifier. Can be any value (e.g., `StrRef0`, `StrRef42004`, `StrRefABC`). TSLPatcher ignores this value for token creation.
- **Value (right side)**: `<source_index>` - The StrRef index in `append.tlk` (or `!SourceFile`) to read from. This is the **actual functional value** that determines what gets appended.

**Behavior**:

- **Appends** a new entry to the **end** of `dialog.tlk` (non-destructive)
- Reads text and sound from `append.tlk` at index `<source_index>` (the value)
- The new entry receives the next available stringref automatically
- Creates token `StrRef{source_index}` dynamically (token number comes from the **value**, not the key)
- Stores that new stringref in memory for use in other sections via the token

**Token Creation Explained**:

The token name is created from the **value** (right side), not the key (left side):

```ini
StrRef0=0      → Appends entry 0, creates token StrRef0 (from value 0)
StrRef0=5     → Appends entry 5, creates token StrRef5 (from value 5)
StrRef42004=0 → Appends entry 0, creates token StrRef0 (from value 0, key ignored)
```

**Examples**:

```ini
[TLKList]
; Key: StrRef0, Value: 0
; Reads entry 0 from append.tlk, appends to dialog.tlk, creates token StrRef0
StrRef0=0

; Key: StrRef1, Value: 1
; Reads entry 1 from append.tlk, appends to dialog.tlk, creates token StrRef1
StrRef1=1

; Key: StrRef42004, Value: 0
; Reads entry 0 from append.tlk (again), appends to dialog.tlk, creates token StrRef0
; Note: The key (42004) is ignored - token comes from value (0)
StrRef42004=0
```

**Design Rationale**:

- The key is arbitrary to allow flexible naming without requiring `append.tlk` entries to be in a specific order
- The value determines token creation, enabling predictable token names regardless of key choice
- This design supports mod compatibility by avoiding hard-coded stringref dependencies

### AppendFile Syntax

**Purpose**: Add entries from a custom TLK file using index mappings

**Syntax**:

```ini
AppendFile<arbitrary_number>=<tlk_filename>
```

**Parameters**:

- **Key (left side)**: `AppendFile<arbitrary_number>` - An arbitrary identifier. The `<number>` can be any value (e.g., `0`, `1`, `42004`, `ABC`). Everything after "AppendFile" until `=` is ignored by the parser.
- **Value (right side)**: `<tlk_filename>` - Name of a TLK file in the source folder OR name of a subsection in the INI

**Behavior**:

- Creates a **new section** `[<tlk_filename>]` if the file doesn't exist in source
- Maps entries from the source TLK to `dialog.tlk` using the subsection mappings
- All entries are **added** (not replaced) to `dialog.tlk`
- For AppendFile, entries are appended and tokens are created from the mapping values

**Subsection Syntax**:

```ini
[<tlk_filename>]
<token_identifier>=<source_index>
StrRef<token_identifier>=StrRef<source_index>  ; Alternative explicit syntax
```

**Subsection Parameters**:

- **Key (left side)**: `<token_identifier>` - An arbitrary identifier for token creation. Can be numeric or use `StrRef` prefix.
- **Value (right side)**: `<source_index>` - The StrRef index in the source TLK file to read from. Token `StrRef{source_index}` is created from this value.

**Examples**:

```ini
[TLKList]
; Key: AppendFile0, Value: planets.tlk
; Creates subsection [planets.tlk] for mappings
AppendFile0=planets.tlk

[planets.tlk]
; Key: 0, Value: 10
; Reads entry 10 from planets.tlk, appends to dialog.tlk, creates token StrRef10
0=10

; Key: 1, Value: 11
; Reads entry 11 from planets.tlk, appends to dialog.tlk, creates token StrRef11
1=11

; Key: StrRef2, Value: StrRef12 (alternative syntax)
; Reads entry 12 from planets.tlk, appends to dialog.tlk, creates token StrRef12
; Note: The "StrRef" prefix in the key is optional and ignored
StrRef2=StrRef12
```

**Important Notes**:

- The `<number>` in `AppendFile<number>` is arbitrary and ignored (everything after "AppendFile" until `=` is discarded)
- After "AppendFile", everything until the next equals sign is ignored
- You can use `AppendFile0`, `AppendFile1`, `MyAppendFile`, etc. - it all works the same
- The subsection `[planets.tlk]` can define mappings using either numeric indices or `StrRef` syntax
- Token names come from the **value** (right side) of subsection mappings, not the key

**Mapping Explanation**:

```ini
[planets.tlk]
0=10  ; Key: 0 (arbitrary), Value: 10 (functional)
          ; Result: Reads entry 10 from planets.tlk, creates token StrRef10
50000=10  ; Key: 50000 (arbitrary), Value: 10 (functional)
          ; Result: Reads entry 10 from planets.tlk, creates token StrRef10
          ; Note: Same result as above - key doesn't matter
```

## Memory System

When TLK entries are **added** via append operations, TSLPatcher stores them in memory for use in other patch sections.

### Memory Storage

```python
# After append operation (StrRef or AppendFile)
memory.memory_str[token_identifier] = new_stringref
```

**Behavior**:

- For **append** operations: Stores the new stringref that was added, mapped to the token identifier
- Token identifier is created from the **value** (right side) used in the entry
- For **replace** operations: Memory is not typically stored (no need since stringref is static)

### Token Creation from Values

`StrRef#` variables are created dynamically from the **values** (right side) of each `[TLKList]` entry, not the keys.

**Example**:

```ini
[TLKList]
; Key: StrRef42004, Value: 0
; Token created: StrRef0 (from value 0, not key 42004)
StrRef42004=0
```

After this entry is processed, `StrRef0` is available for use in other sections like `[2DAList]`.

### Using TLK Memory in Other Sections

**In 2DA files**:

```ini
[TLKList]
; Key: StrRef0, Value: 0
; Appends entry 0 from append.tlk, creates token StrRef0
StrRef0=0

[2DAList]
Table0=spells.2da

[spells.2da]
AddRow0=new_spell
; Store the stringref in 2DA memory for cross-file use
2DAMEMORY0=StrRef0

[new_spell]
; Use the TLK stringref token in the spell name
; Key: name, Value: StrRef0 (token gets replaced with actual stringref)
name=StrRef0
```

**In GFF files**:

```ini
[TLKList]
; Key: StrRef0, Value: 0
; Appends entry 0 from append.tlk, creates token StrRef0
StrRef0=0

[GFFList]
File0=item.uti

[item.uti]
; Key: LocalizedName, Value: StrRef0 (token gets replaced with actual stringref)
LocalizedName=StrRef0
```

**In NSS Scripts (CompileList)**:

```nss
// Script compilation will replace #StrRef# tokens
void main() {
    // #StrRef0# token gets replaced with actual stringref during compilation
    SendMessageToPC(GetFirstPC(), #StrRef0#);
}
```

## Processing Order

The TLKList section is processed very early in the patching pipeline:

```text
Execution Order:
1. [InstallList]     - Copy files to installation
2. [TLKList]         - Add TLK entries (append operations) ← HERE
3. [2DAList]         - Add/Modify 2DA entries
4. [GFFList]         - Add/Modify GFF entries
5. [CompileList]     - Compile NSS scripts (replaces #StrRef# tokens)
6. [HACKList]        - Patch NCS files
7. [SSFList]         - Modify soundset files
```

**Critical Timing**:

- TLK entries are added to the destination target `dialog.tlk` **before** 2DA and GFF modifications
- This ensures stringrefs/tlk entries are available when referenced by other sections
- Script compilation happens **after** TLK processing, so `#StrRef#` tokens can be resolved
- Tokens are substituted in 2DA, GFF, and script files after TLK entries have been appended

## File Structure

### TLK File Format

A TLK file is a binary format containing:

- **Header**: File type (`TLK`), version (`V3.0`), language ID, string count, entries offset
- **Entry Headers**: Flags, sound ResRef (16 bytes), volume/pitch variance (unused), text offset, text length, sound length (unused)
- **Text Data**: Actual string content stored at the specified offsets

**TLK Entry Structure**:

```python
class TLKEntry:
    text: str              # The display text (UTF-8 or cp1252 encoding)
    voiceover: ResRef      # Sound file ResRef (max 16 characters)
    sound_length: float    # Unused by KotOR (present in format but ignored)
```

### KotOR TLK Files

**Standard Files**:

- `dialog.tlk` - Main English dialog (always present in game directory)

**Localized Versions** (exclusively KotOR1 Polish):

- `dialogf.tlk` - Feminine/non-English localized version
- Must match the number of entries in `dialog.tlk` exactly

**Entry Indices**:

- StringRefs start at 0 and increment sequentially
- Valid entries: 0 to (total_entries - 1)
- Reference entries as integers throughout the game and mod files

## Complete Examples

### Example 1: Simple Append with StrRef

Add new string entries from `append.tlk` to `dialog.tlk`:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)

; Key: StrRef0, Value: 0
; Reads entry 0 from append.tlk, appends to dialog.tlk, creates token StrRef0
StrRef0=0

; Key: StrRef1, Value: 1
; Reads entry 1 from append.tlk, appends to dialog.tlk, creates token StrRef1
StrRef1=1

; Key: StrRef2, Value: 2
; Reads entry 2 from append.tlk, appends to dialog.tlk, creates token StrRef2
StrRef2=2
```

**Files**:

- `tslpatchdata/append.tlk` contains entries 0, 1, 2 with your custom text

**Result**:

- Entry 0 from `append.tlk` → New entry appended to `dialog.tlk` (assigned next available stringref, e.g., 123456)
- Entry 1 from `append.tlk` → New entry appended to `dialog.tlk` (assigned next available stringref, e.g., 123457)
- Entry 2 from `append.tlk` → New entry appended to `dialog.tlk` (assigned next available stringref, e.g., 123458)
- These new stringrefs are stored in memory as tokens `StrRef0`, `StrRef1`, `StrRef2` for use in other sections

### Example 2: Append with Custom File

Add entries from a custom TLK file using index mappings:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)

; Key: AppendFile0, Value: planets.tlk
; Creates subsection [planets.tlk] for entry mappings
AppendFile0=planets.tlk

[planets.tlk]
; Key: 0, Value: 10
; Reads entry 10 from planets.tlk, appends to dialog.tlk, creates token StrRef10
0=10

; Key: 1, Value: 11
; Reads entry 11 from planets.tlk, appends to dialog.tlk, creates token StrRef11
1=11

; Key: 2, Value: 12
; Reads entry 12 from planets.tlk, appends to dialog.tlk, creates token StrRef12
2=12
```

**Files**:

- `tslpatchdata/planets.tlk` contains entries with indices 0, 1, 2, ..., 10, 11, 12, ...

**Mapping Explanation**:

- The **keys** (0, 1, 2) in the subsection are arbitrary identifiers
- The **values** (10, 11, 12) specify which entries to read from `planets.tlk`
- Tokens `StrRef10`, `StrRef11`, `StrRef12` are created from the **values**
- Entries are appended to `dialog.tlk` in the order processed

**Result**:

- Entry 10 from `planets.tlk` → New entry appended to `dialog.tlk`, token `StrRef10` created
- Entry 11 from `planets.tlk` → New entry appended to `dialog.tlk`, token `StrRef11` created
- Entry 12 from `planets.tlk` → New entry appended to `dialog.tlk`, token `StrRef12` created

### Example 3: Demonstrating Key Arbitrariness

Illustrate that keys are arbitrary and tokens come from values:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)

; Key: StrRef0, Value: 0 → Creates token StrRef0
StrRef0=0

; Key: StrRef42004, Value: 0 → Still creates token StrRef0 (from value 0)
StrRef42004=0

; Key: StrRef1, Value: 5 → Creates token StrRef5 (from value 5, not key 1)
StrRef1=5
```

**Result**:

- `StrRef0=0` and `StrRef42004=0` both create the same token `StrRef0` (both read entry 0 from `append.tlk`)
- `StrRef1=5` creates token `StrRef5` (reads entry 5, token comes from value 5)
- This demonstrates that keys are arbitrary and tokens are created from values

### Example 4: Combined Append Operations

Use multiple append methods together:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)
!SourceFile=append.tlk

; Key: StrRef0, Value: 0
; Append from default file, creates token StrRef0
StrRef0=0

; Key: StrRef1, Value: 1
; Append from default file, creates token StrRef1
StrRef1=1

; Key: AppendFile0, Value: items.tlk
; Append from custom file
AppendFile0=items.tlk

[items.tlk]
; Key: 0, Value: 100
; Reads entry 100 from items.tlk, creates token StrRef100
0=100

; Key: 1, Value: 101
; Reads entry 101 from items.tlk, creates token StrRef101
1=101
```

**Files**:

- `tslpatchdata/append.tlk` - Standard append file with entries 0, 1
- `tslpatchdata/items.tlk` - Custom TLK with item descriptions at entries 100, 101

**Processing Order** (per mod execution):

1. Append entries 0, 1 from `append.tlk` → Creates tokens `StrRef0`, `StrRef1`
2. Append entries 100, 101 from `items.tlk` → Creates tokens `StrRef100`, `StrRef101`

### Example 5: Localized Version (Polish KotOR1)

Support for feminine/localized versions:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)
!SourceFile=append.tlk
!SourceFileF=appendf.tlk

; Key: StrRef0, Value: 0
; Appends from append.tlk (masculine/English) or appendf.tlk (feminine/Polish)
StrRef0=0

; Key: StrRef1, Value: 1
StrRef1=1
```

**Files**:

- `tslpatchdata/append.tlk` - Masculine/English strings
- `tslpatchdata/appendf.tlk` - Feminine/Polish strings (must have exactly same number of entries, text/sound at each index maps directly.)

**Note**: Both files must have exactly the same number of entries, text/sound at each index maps directly. TSLPatcher will use `appendf.tlk` when processing the feminine/localized version.

## Common Use Cases

### Adding New Dialog for NPCs

**Scenario**: Add custom lines for a new NPC

**Solution**:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)

; Key: StrRef200, Value: 0
; Append greeting line, creates token StrRef0
StrRef200=0

; Key: StrRef201, Value: 1
; Append quest offer, creates token StrRef1
StrRef201=1

; Key: StrRef202, Value: 2
; Append refusal response, creates token StrRef2
StrRef202=2
```

Then reference these tokens in your DLG file:

```ini
[GFFList]
File0=my_npc.dlg

[my_npc.dlg]
; Entry 0 uses StrRef0 (token created from value 0 above)
; Entry 1 uses StrRef1 (token created from value 1 above)
; Entry 2 uses StrRef2 (token created from value 2 above)
```

### Adding Item Descriptions

**Scenario**: Add descriptions for new items

**Solution**:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)

; Key: AppendFile0, Value: items.tlk
AppendFile0=items.tlk

[items.tlk]
; Key: 0, Value: 10 → Creates token StrRef10
0=10  ; Item name

; Key: 1, Value: 11 → Creates token StrRef11
1=11  ; Item description

; Key: 2, Value: 12 → Creates token StrRef12
2=12  ; Another item name

; Key: 3, Value: 13 → Creates token StrRef13
3=13  ; Another item description
```

Reference tokens in UTI files:

```ini
[GFFList]
File0=new_item.uti

[new_item.uti]
; Key: LocalizedName, Value: StrRef10 (token from items.tlk mapping value 10)
LocalizedName=StrRef10

; Key: DescIdentified, Value: StrRef11 (token from items.tlk mapping value 11)
DescIdentified=StrRef11
```

### Translating Mod Content

**Scenario**: Create English and non-English versions

**Solution**:

```ini
[TLKList]
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini or namespaces.ini is located)
!SourceFile=append_en.tlk
!SourceFileF=append_de.tlk

; Key: StrRef0, Value: 0
StrRef0=0

; Key: StrRef1, Value: 1
StrRef1=1

; Key: StrRef2, Value: 2
StrRef2=2
```

**Files**:

- `append_en.tlk` - English strings
- `append_de.tlk` - German strings (must match entry count exactly)

TSLPatcher will use the appropriate file based on game localization.

## Troubleshooting

### Error: "Invalid syntax found in [TLKList]"

**Cause**: Unrecognized key format

**Solutions**:

- Check for typos in key names
- Ensure you're using one of the supported syntaxes: `StrRef<key>=<value>` or `AppendFile<key>=<value>`
- Verify the key matches the expected pattern

**Correct Syntaxes**:

```ini
; StrRef syntax: Key can be anything, value must be numeric
StrRef624=0
StrRef0=5

; AppendFile syntax: Key starts with "AppendFile", value is filename
AppendFile0=file.tlk
AppendFile1=another.tlk
```

### Error: "Could not parse 'key=value' in [TLKList]"

**Cause**: Invalid numeric values or malformed entries

**Solutions**:

- Ensure values (right side) are valid integers for StrRef/AppendFile mappings
- Check that numeric keys can be parsed as integers if using numeric format
- Verify no extra spaces or invalid characters

**Correct**:

```ini
StrRef0=0  ; Key: StrRef0, Value: 0
StrRef1=123  ; Key: StrRef1, Value: 123
```

**Incorrect**:

```ini
StrRef0=abc  ; Value must be numeric
StrRef=0  ; Missing numeric part in key
```

### Error: "Section [filename] not found"

**Cause**: Referenced TLK file or subsection doesn't exist

**Solutions**:

- Create the subsection in the INI if using internal mappings:

  ```ini
  ; Key: AppendFile0, Value: myfile.tlk
  AppendFile0=myfile.tlk

  ; Must create this subsection
  [myfile.tlk]
  ; Key: 0, Value: 1
  0=1
  ```

- Or ensure the file exists in the source folder if using external TLK files
- Check `!DefaultSourceFolder` path is correct

### Error: "Cannot replace nonexistent stringref in dialog.tlk"

**Cause**: Trying to replace an entry that doesn't exist (if using replace functionality)

**Solutions**:

- For new content, use append syntax (`StrRef` or `AppendFile`) instead of replace
- Verify the stringref number is correct if you must use replace for error fixing
- Remember: **Always use append for new content** - see [Replace Functionality Warning](#replace-functionality-warning)

**Adding New** (use this):

```ini
; Key: StrRef0, Value: 0
; Appends new entry, creates token StrRef0
StrRef0=0
```

### Issue: Entries Not Appearing

**Cause**: Multiple possible issues

**Solutions**:

- Check file paths: `!DefaultSourceFolder` and file locations
- Verify TLK file format: must be valid binary TLK
- Check file encoding: should be UTF-8 or cp1252
- Ensure the file is in the tslpatchdata folder (or specified source folder)
- Review the log for processing errors
- Verify keys and values are correctly formatted

### Issue: Wrong Token Created

**Cause**: Confusion about token creation from keys vs values

**Solutions**:

- **Remember**: Tokens are created from **values** (right side), not keys (left side)
- `StrRef0=5` creates token `StrRef5` (from value 5)
- `StrRef42004=0` creates token `StrRef0` (from value 0, key ignored)

**Correct Understanding**:

```ini
; Key: StrRef0, Value: 5 → Token: StrRef5 (from value)
StrRef0=5

; Key: StrRef999, Value: 5 → Token: StrRef5 (from value, key doesn't matter)
StrRef999=5
```

### Issue: Memory Tokens Not Working

**Cause**: Token not created or not accessible in other sections

**Solutions**:

- Verify the stringref was actually added (check logs)
- Ensure you're using the correct token name (created from **value**, not key)
- Check memory is being used in the correct execution order
- Tokens are only created for **append** operations, not replace operations

**Example**:

```ini
[TLKList]
; Key: StrRef0, Value: 0 → Creates token StrRef0
StrRef0=0

[2DAList]
Table0=spells.2da

[spells.2da]
; Key: name, Value: StrRef0 (use token from value, not key)
name=StrRef0
```

### Issue: Files with Many Entries

**Best Practice**: Use AppendFile with subsections for clarity

**Good**:

```ini
[TLKList]
; Key: AppendFile0, Value: items.tlk
AppendFile0=items.tlk

[items.tlk]
; Key: 0, Value: 100 → Token: StrRef100
0=100
; Key: 1, Value: 101 → Token: StrRef101
1=101
; ... many more entries
```

**Less Ideal** (but still works):

```ini
[TLKList]
; Key: StrRef0, Value: 0 → Token: StrRef0
StrRef0=0
; Key: StrRef1, Value: 1 → Token: StrRef1
StrRef1=1
; Key: StrRef2, Value: 2 → Token: StrRef2
StrRef2=2
; ... 200 more lines
```

## Best Practices

### 1. Organization

- Group related entries in separate TLK files
- Use descriptive file names: `npcs.tlk`, `items.tlk`, `planets.tlk`
- Keep the main INI clean with AppendFile/StrRef references
- Document which tokens correspond to which content

### 2. Token Management

- **Always remember**: Tokens come from **values** (right side), not keys (left side)
- Use consistent value numbering to create predictable token names
- Document token usage in comments:

  ```ini
  ; Key: StrRef0, Value: 0 → Creates token StrRef0 for NPC greeting
  StrRef0=0
  ```

### 3. Compatibility

- **Always use append for new content** - this is TSLPatcher's design
- Never use replace functionality except for fixing existing errors (see [Replace Functionality Warning](#replace-functionality-warning))
- Document which stringrefs are custom vs modified
- Use descriptive token names by choosing appropriate values

### 4. Testing

- Verify all TLK files are valid before packaging
- Check stringref assignments in logs
- Test with multiple mods installed to check compatibility
- Use `KotorDiff` to compare before/after `dialog.tlk`
- Verify tokens are correctly created and accessible

### 5. File Management

- Keep source TLK files readable (use JSON export for debugging)
- Maintain consistent naming: `append.tlk`, `appendf.tlk`
- Version control your TLK files separately from other mod files
- Ensure `append.tlk` and `appendf.tlk` have matching entry counts if using localized versions

### 6. Localization

- If supporting multiple languages, maintain parallel TLK files
- Ensure entry counts match exactly between files
- Use `!SourceFileF` for feminine/localized versions (exclusively KotOR1 Polish)
- Document language support in mod documentation

### 7. Key/Value Clarity

- Always document in comments which is key vs value:

  ```ini
  ; Format: Key=Value
  ; Key: StrRef0 (arbitrary), Value: 0 (functional - creates token StrRef0)
  StrRef0=0
  ```

- Use consistent key naming for readability (even though keys are arbitrary)
- Choose values that create meaningful token names

## Reference

### Supported Entry Patterns

| Pattern | Syntax | Key (Left) | Value (Right) | Purpose | Replacement |
|---------|--------|------------|---------------|---------|-------------|
| StrRef | `StrRef<key>=<value>` | Arbitrary identifier | Source StrRef index | Append from default file | No |
| AppendFile | `AppendFile<key>=<value>` | Arbitrary identifier | TLK filename | Append from custom file | No |

### Memory System Reference

```python
# After StrRef append
# Key: StrRef0, Value: 0 → Creates token StrRef0
# Memory: memory.memory_str[0] = new_stringref (from dialog.tlk append)

# After AppendFile append
# Subsection: Key: 0, Value: 10 → Creates token StrRef10
# Memory: memory.memory_str[10] = new_stringref (from dialog.tlk append)
```

**Key Points**:

- Token identifier comes from **value** (right side), not key (left side)
- Memory stores the new stringref that was appended to `dialog.tlk`
- Tokens are available for use in `[2DAList]`, `[GFFList]`, and `[CompileList]` sections

### Processing Flow

1. Parse [TLKList] section
2. Load source TLK files from `!SourceFile`/`!SourceFileF` e.g. `!SourceFile=append.tlk`
3. For each StrRef entry:
   - Parse: *Key* (ignored), *Value* (source index)
   - Load entry from source file at *Value* index
   - Append to dialog.tlk (gets new stringref)
   - Create token StrRef{value} from *Value* to store the new stringref
4. For each AppendFile entry:
   - Parse: Key (part after the word 'append' is ignored), *Value* (filename) e.g. `AppendFile0=some_append_contents.tlk`
   - Parse subsection [filename] mappings
   - For each mapping:
     - Parse: *Key* (ignored), *Value* (source index)
     - Load entry from referenced file at *Value* index
     - Append to dialog.tlk (gets new stringref)
     - Create token StrRef{value} from *Value* to store the new stringref
5. Tokens are now available for substitution in:
   - [2DAList] sections (2DAMEMORY#=StrRef#)
   - [GFFList] sections (FieldName=StrRef#)
   - [CompileList] scripts (#StrRef# tokens)

### Token Substitution Examples

**In 2DA files**:

```ini
; Key: name, Value: StrRef0
; 'name' in the 2DA would be replaced with the contents of StrRef0 during processing
name=StrRef0
```

**In GFF files**:

```ini
[GFFList]
File0=my_item.uti

[my_item.uti]
; Modify root-level field with StrRef token
LocalizedName=StrRef0

; Modify nested field (2 levels deep)
Comment(strref)=StrRef1

; Add nested property structure with StrRef usage
AddField0=new_property

[new_property]
FieldType=Struct
Path=PropertyList        ; Level 1: PropertyList
Label=
TypeId=7
AddField0=property_fields

[property_fields]
FieldType=Struct
Path=                    ; Level 2: Inherits from PropertyList\{index}\
Label=CostTable          ; Nested struct within property
TypeId=0
AddField0=name_field

[name_field]
FieldType=ExoLocString
Path=                    ; Level 3: Inherits full nested path
Label=Name
StrRef=StrRef2          ; StrRef token used in nested localized string
lang0=Custom Property Name
```

**In NSS scripts**:

```nss
// Token #StrRef0# gets replaced with actual stringref during compilation
SendMessageToPC(GetFirstPC(), #StrRef0#);
```

## Related Documentation

- [TSLPatcher's Official Readme](TSLPatcher's-Official-Readme.md) - General TSLPatcher information
- [TSLPatcher 2DAList Syntax](TSLPatcher-2DAList-Syntax.md) - How to modify 2DA files
- [TSLPatcher GFFList Syntax](TSLPatcher-GFFList-Syntax.md) - How to modify GFF files
- [Mod Creation Best Practices](Mod-Creation-Best-Practices.md) - Best practices for modding
- [HoloPatcher Documentation](HoloPatcher.md) - PyKotor implementation details
