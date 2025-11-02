# TSLPatcher GFFList Syntax Documentation

## Overview

The `[GFFList]` section in TSLPatcher's changes.ini file enables you to modify GFF (Generic File Format) files used throughout KotOR. GFF is a hierarchical binary format used for various game resources including creature templates (.UTC), item templates (.UTI), dialogue files (.DLG), placeables (.UTP), encounters (.UTE), triggers (.UTT), waypoints (.UTW), sounds (.UTS), modules (.MOD), areas (.ARE), journal entries (.JRL), paths (.PTH), module info (.IFO), and scripts (.GIT).

## Table of Contents

- [Basic Structure](#basic-structure)
- [File-Level Configuration](#file-level-configuration)
- [Modifying Existing Fields](#modifying-existing-fields)
- [Adding New Fields](#adding-new-fields)
- [Field Types and Value Syntax](#field-types-and-value-syntax)
- [Memory Token System](#memory-token-system)
- [Nested Structures](#nested-structures)
- [Special Features](#special-features)
- [Complete Examples](#complete-examples)

## Basic Structure

```ini
[GFFList]
!DefaultDestination=override
!DefaultSourceFolder=.  ; Note: `.` refers to the tslpatchdata folder (where changes.ini is located)
File0=example.dlg
Replace0=different_dlg.dlg

[example.dlg]
!Destination=override
!SourceFolder=.
!SourceFile=source.dlg
!ReplaceFile=1

; Modify existing fields
FieldName=123
NestedField\0\SubField=value

; Add new fields
AddField0=new_field_add

[new_field_add]
FieldType=Byte
Path=
Label=MyNewField
Value=42

; Use 2DA memory tokens
2DAMEMORY0=!FieldPath
2DAMEMORY1=2DAMEMORY2
```

The `[GFFList]` section declares GFF files to patch. Each entry references another section with the same name as the filename.

## File-Level Configuration

### Top-Level Keys in [GFFList]

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `!DefaultDestination` | string | `override` | Default destination for all GFF files in this section |
| `!DefaultSourceFolder` | string | `.` | Default source folder for GFF files. This is a relative path from `mod_path`, which is typically the `tslpatchdata` folder (the parent directory of the `changes.ini` file). The default value `.` refers to the `tslpatchdata` folder itself. Path resolution: `mod_path / !DefaultSourceFolder / filename` |

### File Section Configuration

Each GFF file requires its own section (e.g., `[example.dlg]`).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `!Destination` | string | Inherited from `!DefaultDestination` | Where to save the modified file (`override` or `path\to\file.mod`) |
| `!SourceFolder` | string | Inherited from `!DefaultSourceFolder` | Source folder for the GFF file. Relative path from `mod_path` (typically the tslpatchdata folder). When `.`, refers to the tslpatchdata folder itself. |
| `!SourceFile` | string | Same as section name | Alternative source filename |
| `!ReplaceFile` | 0/1 | 0 | Overwrite existing file before modifications |

**Destination Values:**

- `override` or empty: Save to the Override folder
- `Modules\module.mod`: Insert into an ERF/MOD/RIM archive
- Use backslashes for path separators

## Modifying Existing Fields

To change an existing field's value, use the field name as the key:

```ini
[example.uti]
; Modify root-level field
LocalizedName=strref12345

; Modify nested field (use backslash to separate path components)
PropertiesList\0\Subtype=5
Comment(objref)=2DAMEMORY10

; Modify localized string strref
Comments(strref)=123

; Modify localized string substring (lang0 = English)
Comments(lang0)=Hello World

; Modify vector/orientation
Position=1.5|2.0|3.0
Orientation=0.0|0.0|0.0|1.0
```

### Field Path Syntax

- Use backslash (`\`) to separate hierarchy levels
- Use numeric indices for list elements: `ListName\0\Field`
- Case-sensitive labels
- Parenthesis syntax for complex types:
  - `FieldName(strref)` for localized string strref
  - `FieldName(lang0)` through `FieldName(lang9)` for language/gender strings

**Supported Memory Token Formats:**

- `StrRef#` - References TLK memory token
- `2DAMEMORY#` - References 2DA memory token

## Adding New Fields

Use `AddFieldN` keys to define new fields. Each requires its own section:

```ini
[example.uti]
AddField0=new_item_property

[new_item_property]
FieldType=Word
Path=
Label=NewProperty
Value=123
```

### AddField Section Structure

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `FieldType` | string | Yes | One of: Byte, Char, Word, Short, DWORD, Int, Int64, Double, Float, ExoString, ResRef, ExoLocString, Binary, Struct, List, Orientation, Position |
| `Label` | string | Yes* | Field name (max 16 alphanumeric chars, no spaces) |
| `Path` | string | No | Field location (empty = root) |
| `Value` | varies | Conditional | Field value (see Field Types below) |
| `StrRef` | int/string | LocString only | TLK stringref or token |
| `TypeId` | int/string | Struct only | Struct Type ID or `ListIndex` |
| `lang#` | string | LocString only | Localized string entries |
| `2DAMEMORY#` | string | No | Store field path or reference |

*Label is optional (blank) for STRUCTs added to LIST fields.

### Nested AddField Modifiers

Add nested structures via `AddFieldN` in an AddField section:

```ini
[example.uti]
AddField0=new_list

[new_list]
FieldType=List
Path=
Label=NewList
AddField0=list_entry

[list_entry]
FieldType=Struct
Path=
Label=
TypeId=7
2DAMEMORY0=ListIndex
AddField0=entry_field

[entry_field]
FieldType=Byte
Path=
Label=EntryField
Value=42
```

## Field Types and Value Syntax

### Integer Types

| Field Type | Size | Range | Example |
|------------|------|-------|---------|
| Byte (UInt8) | 8-bit unsigned | 0 to 255 | `Value=128` |
| Char (Int8) | 8-bit signed | -128 to 127 | `Value=-50` |
| Word (UInt16) | 16-bit unsigned | 0 to 65535 | `Value=1024` |
| Short (Int16) | 16-bit signed | -32768 to 32767 | `Value=-4096` |
| DWORD (UInt32) | 32-bit unsigned | 0 to 4294967295 | `Value=123456` |
| Int (Int32) | 32-bit signed | -2147483648 to 2147483647 | `Value=-1000000` |
| Int64 | 64-bit signed | -9223372036854775808 to 9223372036854775807 | `Value=1234567890` |

### Float Types

| Field Type | Size | Precision | Example |
|------------|------|-----------|---------|
| Float (Single) | 32-bit | ~7 digits | `Value=3.14159` |
| Double | 64-bit | ~15 digits | `Value=2.718281828` |

### String and Resource Types

| Field Type | Description | Example |
|------------|-------------|---------|
| ExoString | Null-terminated string | `Value=Hello World` |
| ResRef | Resource reference (max 16 chars) | `Value=myscript` |
| Binary | Binary data (hex/base64) | `Value=0xFF00FF00` or `Value=base64data` (HoloPatcher only) |

### Complex Types

#### ExoLocString (Localized String)

```ini
[localized_field]
FieldType=ExoLocString
Path=
Label=MyLocalizedString
StrRef=-1
lang0=Hello World
lang3=Bonjour le monde
```

- `StrRef`: Numeric value, `StrRef#`, `2DAMEMORY#`, or `-1`
- `lang#`: Language+gender substring (see table below)
- Use `<#LF#>` for linefeeds/carriage returns in lang# values

#### Position (Vector3)

```ini
[position_field]
FieldType=Position
Path=
Label=Location
Value=1.5|2.0|3.0
```

Three float coordinates (X, Y, Z) separated by `|`.

#### Orientation (Vector4)

```ini
[orientation_field]
FieldType=Orientation
Path=
Label=Rotation
Value=0.0|0.0|0.0|1.0
```

Four float components (quaternion) separated by `|`.

#### Struct

```ini
[struct_field]
FieldType=Struct
Path=
Label=MyStruct
TypeId=123
AddField0=nested_field
```

- `TypeId`: Numeric Type ID, `ListIndex`, `StrRef#`, or `2DAMEMORY#`
- `AddFieldN`: Child fields

#### List

```ini
[list_field]
FieldType=List
Path=
Label=MyList
AddField0=first_entry
AddField1=second_entry
```

- Contains `AddFieldN` entries for each element
- Elements are typically STRUCTs without labels

#### Binary (HoloPatcher Only)

```ini
[binary_field]
FieldType=Binary
Path=
Label=BinaryData
Value=0xFF00FF00
```

**Supported formats:**

1. Binary string: `Value=10101010` (8-bit chunks)
2. Hex string: `Value=0xFF00FF00` or `Value=FF00FF00` (even length)
3. Base64: `Value=SGVsbG8gV29ybGQ=`

The patcher auto-detects the format.

### Language/Gender IDs for LocString

| ID | Language | Gender |
|----|----------|--------|
| 0 | English | Male |
| 1 | English | Female |
| 2 | French | Male |
| 3 | French | Female |
| 4 | German | Male |
| 5 | German | Female |
| 6 | Italian | Male |
| 7 | Italian | Female |
| 8 | Spanish | Male |
| 9 | Spanish | Female |

## Memory Token System

### 2DAMEMORY Tokens

Store and retrieve 2DA data:

```ini
[example.uti]
; Store root-level field path
2DAMEMORY0=!FieldPath

; Copy value between tokens
2DAMEMORY1=2DAMEMORY2

; Store list index
AddField0=new_list_entry
[new_list_entry]
FieldType=Struct
Path=
Label=
TypeId=5
2DAMEMORY0=ListIndex
```

**2DAMEMORY# Usage:**

1. At file level:
   - `2DAMEMORY#=!FieldPath` - Store absolute field path
   - `2DAMEMORY#=2DAMEMORY#` - Copy token value
   - Numeric ranges and 2DA operations not supported

2. In AddField sections:
   - `2DAMEMORY#=ListIndex` - Store list index
   - `2DAMEMORY#=!FieldPath` - Store field path
   - `2DAMEMORY#=2DAMEMORY#` - Copy token value

### StrRef Tokens

Reference TLK entries:

```ini
[example.uti]
; Direct strref reference
LocalizedName=strref12345

; Use TLK memory token
LocalizedName=StrRef5

; In AddField with LocString
AddField0=localized_description
[localized_description]
FieldType=ExoLocString
Path=
Label=Description
StrRef=StrRef8
```

### Using Memory Tokens as Values

```ini
; Use 2DA token as field value
[example.uti]
ModelVariation=2DAMEMORY5

; Use TLK token as field value
LocalizedName=StrRef3

; Use memory in nested fields
AddField0=dynamic_property
[dynamic_property]
FieldType=Word
Path=
Label=PropertyValue
Value=2DAMEMORY10
```

## Nested Structures

### Adding Fields to Existing Lists

```ini
[example.dlg]
AddField0=new_reply_entry

[new_reply_entry]
FieldType=Struct
Path=RepliesList
Label=
TypeId=5
2DAMEMORY0=ListIndex
AddField0=reply_text
AddField1=reply_sound

[reply_text]
FieldType=ExoLocString
Path=
Label=Text
StrRef=-1
lang0=New reply option

[reply_sound]
FieldType=ResRef
Path=
Label=Sound
Value=
```

Use blank `Path` and `Label` for LIST elements. For nested fields, `Path` inherits from the parent. If the parent has `Path=ParentList` and you don't specify `Path=` for a child, it inherits `ParentList`.

### Nested STRUCT Fields

```ini
[example.uti]
AddField0=item_properties

[item_properties]
FieldType=List
Path=
Label=PropertyList
AddField0=property_struct

[property_struct]
FieldType=Struct
Path=
Label=
TypeId=7
AddField0=property_subtype
AddField1=property_value

[property_subtype]
FieldType=Byte
Path=
Label=Subtype
Value=8

[property_value]
FieldType=Int
Path=
Label=Value
Value=123
```

## Special Features

### Dynamic Field Paths (2DAMEMORY with !FieldPath)

Store and use field paths dynamically:

```ini
[example.dlg]
; First, add a field and store its path
AddField0=dynamic_reply
[dynamic_reply]
FieldType=Struct
Path=RepliesList
Label=
TypeId=5
AddField0=text_field
2DAMEMORY0=!FieldPath

[text_field]
FieldType=ExoLocString
Path=
Label=Text
StrRef=-1
lang0=Dynamic reply text

; Later, use that stored path to modify the field
2DAMEMORY0(strref)=StrRef50
```

Store the path in a 2DAMEMORY token (`!FieldPath`), then use that token as the path.

### ListIndex Type ID

Auto-set STRUCT Type IDs to the list index:

```ini
[example.jrl]
AddField0=journal_category
[journal_category]
FieldType=Struct
Path=Categories
Label=
TypeId=ListIndex
AddField0=category_name
```

`ListIndex` assigns the index where the STRUCT is added.

<details>
<summary><strong>Internal Implementation Note: <code>&gt;&gt;##INDEXINLIST##&lt;&lt;</code> Sentinel</strong> (click to show/hide)</summary>

<p>
<b>Note:</b> The following is relevant only for code internals and is not required for normal TSLPatcher usage or configuration.
</p>

When adding <code>STRUCT</code> fields programmatically, the field path automatically includes <code>&gt;&gt;##INDEXINLIST##&lt;&lt;</code> as a placeholder for the list index. This sentinel is resolved to the actual numeric index during processing.

</details>

### ExclusiveColumn (in Nested 2DA Integration)

GFFList does not support 2DA-style ExclusiveColumn.

## Complete Examples

### Example 1: Simple Item Template Modification

```ini
[GFFList]
File0=my_item.uti

[my_item.uti]
!Destination=override

; Modify existing fields
LocalizedName=strref50000
Description=strref50001
BaseItem=28
; Add new property
AddField0=new_property

[new_property]
FieldType=Struct
Path=PropertyList
Label=
TypeId=7
AddField0=subtype_field
AddField1=value_field

[subtype_field]
FieldType=Word
Path=
Label=Subtype
Value=15

[value_field]
FieldType=Int
Path=
Label=Value
Value=500
```

### Example 2: Dialog File with New Branches

```ini
[GFFList]
File0=my_dialog.dlg

[my_dialog.dlg]
!Destination=override

; Add new entry
AddField0=new_entry

[new_entry]
FieldType=Struct
Path=EntryList
Label=
TypeId=0
2DAMEMORY0=ListIndex
AddField0=speaker
AddField1=text
AddField2=replies

[speaker]
FieldType=ResRef
Path=
Label=Speaker
Value=npc_speaker

[text]
FieldType=ExoLocString
Path=
Label=Text
StrRef=-1
lang0=Welcome to my mod!

[replies]
FieldType=List
Path=
Label=RepliesList
AddField0=reply1

[reply1]
FieldType=Struct
Path=
Label=
TypeId=0
AddField0=reply_text

[reply_text]
FieldType=ExoLocString
Path=
Label=Text
StrRef=-1
lang0=Thank you!
```

### Example 3: Creature Template with Dynamic Data

```ini
[GFFList]
File0=new_creature.utc

[new_creature.utc]
!Destination=override

; Use 2DA memory token for appearance (set elsewhere)
AddField0=appearance_value

[appearance_value]
FieldType=Word
Path=
Label=Appearance_Type
Value=2DAMEMORY5

; Add localized name using TLK token
AddField0=name_field

[name_field]
FieldType=ExoLocString
Path=
Label=LocalizedName
StrRef=StrRef0
lang0=Custom Creature
```

### Example 4: Journal Entry

```ini
[GFFList]
File0=global.jrl

[global.jrl]
!Destination=override

; Add new category with ListIndex
AddField0=new_category

[new_category]
FieldType=Struct
Path=Categories
Label=
TypeId=ListIndex
AddField0=category_strref

[category_strref]
FieldType=ExoLocString
Path=
Label=Name
StrRef=StrRef100
lang0=My Custom Quests
```

### Example 5: Complex Nested Structure

```ini
[GFFList]
File0=complex_item.uti

[complex_item.uti]
!Destination=override

; Add properties list with multiple entries
AddField0=properties_list

[properties_list]
FieldType=List
Path=
Label=PropertyList
AddField0=property1
AddField1=property2
AddField2=property3

[property1]
FieldType=Struct
Path=
Label=
TypeId=7
AddField0=prop_subtype
AddField1=prop_value
AddField2=prop_parameter1
AddField3=prop_parameter2
AddField4=prop_cost

[prop_subtype]
FieldType=Word
Path=
Label=Subtype
Value=12

[prop_value]
FieldType=Int
Path=
Label=Value
Value=10

[prop_parameter1]
FieldType=DWORD
Path=
Label=Parameter1
Value=0

[prop_parameter2]
FieldType=DWORD
Path=
Label=Parameter2
Value=0

[prop_cost]
FieldType=DWORD
Path=
Label=Cost
Value=0

[property2]
FieldType=Struct
Path=
Label=
TypeId=7
AddField0=prop_subtype2
AddField1=prop_value2

[prop_subtype2]
FieldType=Word
Path=
Label=Subtype
Value=25

[prop_value2]
FieldType=Int
Path=
Label=Value
Value=5

[property3]
FieldType=Struct
Path=
Label=
TypeId=7
AddField0=prop_subtype3
AddField1=prop_value3

[prop_subtype3]
FieldType=Word
Path=
Label=Subtype
Value=30

[prop_value3]
FieldType=Int
Path=
Label=Value
Value=15
```

## Common Patterns

### Pattern 1: Store and Reference List Index

```ini
[GFFList]
File0=item.uti

[item.uti]
; Add struct to list, store index
AddField0=store_index_property

[store_index_property]
FieldType=Struct
Path=PropertyList
Label=
TypeId=7
2DAMEMORY0=ListIndex

; Later, use that index elsewhere
Index=2DAMEMORY0
```

### Pattern 2: Dynamic Localized Strings

```ini
[GFFList]
File0=dialog.dlg

[dialog.dlg]
; Add entry with stored strref
AddField0=entry_with_strref

[entry_with_strref]
FieldType=Struct
Path=EntryList
Label=
TypeId=0
AddField0=localized_text

[localized_text]
FieldType=ExoLocString
Path=
Label=Text
StrRef=StrRef50
lang0=English text
lang2=French text
lang4=German text
```

### Pattern 3: Cross-Reference Tokens

```ini
[GFFList]
File0=templates.uti

[templates.uti]
; Store value from 2DA
AddField0=from_2da

[from_2da]
FieldType=Word
Path=
Label=From2DA
Value=2DAMEMORY10

; Copy 2DA token
2DAMEMORY20=2DAMEMORY10

; Use copied token
AddField0=use_copied

[use_copied]
FieldType=Int
Path=
Label=Value
Value=2DAMEMORY20
```

## Best Practices

1. Unique labels across each GFF hierarchy level
2. Prefer memory tokens for dynamic values
3. List indices start at 0
4. Backslash path separators for nested paths
5. Case-sensitive field names
6. Verify file structure with a GFF editor
7. Sort complex nested structures for clarity
8. Use meaningful identifiers for AddField sections

## Error Handling

Common mistakes:

- Modifying non-existent fields
- Invalid FieldType
- Missing required keys
- Circular memory references
- Invalid 2DAMEMORY/StrRef syntax

PyKotor validates configuration and logs errors during INI loading and patching.

## Compatibility

Tested on:

- HoloPatcher
- TSLPatcher v1.2.10b
- PyKotor’s TSLPatcher implementation
- KotOR1/KotOR2 GFF files

Field type compatibility:

- All standard types supported
- Nested structures supported
- Memory tokens supported
- Dynamic paths supported

## Additional Resources

- [TSLPatcher Official Readme](TSLPatcher's-Official-Readme.md)
- [GFF Data Structures](pykotor/resource/formats/gff/gff_data.py)
- [TSLPatcher Reader](pykotor/tslpatcher/reader.py)
- [GFF Modifications](pykotor/tslpatcher/mods/gff.py)

## Version History

- 1.2.10b: Initial release
- 1.2.9b: Field modification when adding duplicate fields
- 1.2.8b10: Bug fixes
- 1.2.7b9: Dynamic field paths (`!FieldPath`)
- 1.2.7b4: Multiple setups support
- 1.2.6b3: SSF support added
- 1.2a: AddField support

---

**For issues or questions**, check PyKotor’s GitHub Issues or the KotOR modding forums.
