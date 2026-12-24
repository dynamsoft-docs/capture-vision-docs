---
layout: default-layout
title: Recursive - Dynamsoft Capture Vision Parameters
description: Reference for the Recursive parameter in the Dynamsoft Capture Vision ImageSource object, which indicates whether image files are fetched from subdirectories recursively (1) or only from the top-level directory (0).
keywords: Recursive, ISA
---
# Recursive

Parameter `Recursive` indicates whether to fetch files recursively.

## JSON Structure

**Location in template:**
```
ImageSourceOptions
    └── Recursive
```

**Parent object:** [ImageSource]({{ site.dcvb_parameters_reference }}image-source-options/index.html) object

**Example:**

```json
{
    "Recursive": 1
}
```

> [!NOTE]
> - This snippet shows only the `Recursive` parameter.
> - To use it, embed this parameter within an [ImageSource]({{ site.dcvb_parameters_reference }}image-source-options/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

| Recursive Parameter Details |
| :-------------------------- |
| **Description**<br>Use 0 (false) and 1 (true) to define whether to fetch files. |
| **Type**<br>*int* |
| **Value range**<br>[0,1] |
| **Default Value**<br>1 |
