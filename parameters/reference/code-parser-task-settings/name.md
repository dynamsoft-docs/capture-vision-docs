---
layout: default-layout
title: Name - Dynamsoft Capture Vision Parameter Reference CodeParserTaskSetting Object.
description: The parameter Name defines the unique identifier of a CodeParserTaskSetting object.
keywords: top-level object, name, unique identifier
---
# Name

Parameter `Name` represents the name of a `CodeParserTaskSetting` object, which serves as its unique identifier.

## JSON Structure

**Location in template:**
```
CodeParserTaskSettingOptions[i]
    └── Name
```

**Parent object:** [CodeParserTaskSetting]({{ site.dcvb_parameters_reference }}code-parser-task-settings/index.html) object

**Example:**

```json
{
    "Name" : "cp_0"
}
```

> [!NOTE]
> - This snippet shows only the `Name` parameter.
> - To use it, embed this parameter within a [CodeParserTaskSetting]({{ site.dcvb_parameters_reference }}code-parser-task-settings/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

| Parameter Details |
| :----------------------------------- |
| **Type**<br>*String* |
| **Default Value**<br>It must be a mandatory setting value. |
| **Remarks**<br>It must be a unique name. |
