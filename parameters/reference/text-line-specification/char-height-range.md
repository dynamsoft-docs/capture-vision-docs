---
layout: default-layout
title: CharHeightRange - Dynamsoft Label Recognizer Parameters
description: The parameter CharHeightRange of Dynamsoft Label Recognizer defines the range of the character height.
keywords: Character height range
---

# CharHeightRange

Parameter `CharHeightRange` defines the range of the character height (in pixels or a percentage value relative to the height of the `targetROI`).

## JSON Structure

**Location in template:**
```
TextLineSpecificationOptions[i]
    └── CharHeightRange
```

**Parent object:** [TextLineSpecification]({{ site.dcvb_parameters_reference }}text-line-specification/index.html) object

**Example:**

```json
{
    "CharHeightRange": [ 800, 1000, 1 ]
}
```

> [!NOTE]
> - This snippet shows only the `CharHeightRange` parameter.
> - To use it, embed this parameter within a [TextLineSpecification]({{ site.dcvb_parameters_reference }}text-line-specification/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)


## Parameter Details

| CharHeightRange Parameter Details |
| :-------------------------------- |
| **Type**<br>*int Array* |
| **Range**<br>The third member should be 0 or 1, which determines whether the range is measured by thousandth. If measured by thousandth, the first 2 members should be int values between 1 and 1000. Otherwise, they should be between 1 and 0x7fffffff. |
| **Default Value**<br>[20, 1000, 1] |
| **Remarks**<br>Format: [MinHeight, MaxHeight, ByThousandth]. |
