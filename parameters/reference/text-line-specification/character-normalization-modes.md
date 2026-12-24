---
layout: default-layout
title: CharacterNormalizationModes - Dynamsoft Label Recognizer Parameters
description: The parameter CharacterNormalizationModes of Dynamsoft Label Recognizer defines how to normalize the characters.
keywords: Character normalization
---

# CharacterNormalizationModes

Parameter `CharacterNormalizationMode` defines an array of character normalization modes to implement. The array index represents the priority of the item. The smaller the index is, the higher the priority is.

## JSON Structure

**Location in template:**
```
TextLineSpecificationOptions[i]
    └── CharacterNormalizationModes
```

**Parent object:** [TextLineSpecification]({{ site.dcvb_parameters_reference }}text-line-specification/index.html) object

**Example:**

```json
{
    "CharacterNormalizationModes": 
    [
        {
            "Mode": "CNM_MORPH",
            "MorphOperation": "Close",
            "MorphArgument": "3"
        },
        {
            "Mode": "CNM_SKIP"
        }
    ]
}
```

> [!NOTE]
> - This snippet shows only the `CharacterNormalizationModes` parameter.
> - To use it, embed this parameter within a [TextLineSpecification]({{ site.dcvb_parameters_reference }}text-line-specification/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)


## Parameter Details

Parameter `CharacterNormalizationModes` consists of a group of character normalization mode objects. Each character normalization mode object includes a candidate mode and a series of mode arguments. The mode arguments of the character normalization mode object are shown as follows:

### Mode Arguments

<table style = "text-align:left">
    <thead>
        <tr>
            <th nowrap="nowrap">Mode Argument Name</th>
            <th nowrap="nowrap">Mode Argument Summary</th>
        </tr>
    </thead>
    <tr>
        <td rowspan = "4" style="vertical-align:text-top">Mode<br>(Required)</td>
        <td><b>Description</b><br>
            Specifies a mode for character normalization.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            String
        </td>
    </tr>
    <tr>
        <td><b>Candidate Mode List</b>
                <br>CNM_MORPH
                <br>CNM_AUTO
                <br>CNM_SKIP
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            ["CNM_AUTO"]
        </td>
    </tr>
    <tr>
        <td rowspan = "5" style="vertical-align:text-top">MorphOperation<br>(Optional)</td>
        <td><b>Description</b><br>
            Sets the morph operation.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            String
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>"Erode", "Dilate", "Open" or "Close"
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            "Close"
        </td>
    </tr>
    <tr>
        <td><b>Remarks</b><br>
            "Erode": Perform erosion process.<br>
            "Dilate": Perform dilation process.<br>
            "Open": Perform erosion first, then perform dilation.<br>
            "Close": Perform dilation first, then perform erosion.
        </td>
    </tr>
    <tr>
        <td rowspan = "5" style="vertical-align:text-top">MorphArgument<br>(Optional)</td>
        <td><b>Description</b><br>
            Sets the argument of the morphological operation.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            String
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>
            A string value.
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            "3"
        </td>
    </tr>
    <tr>
        <td><b>Remarks</b><br>
            Only available for "CNM_MORPH".
        </td>
    </tr>
</table>

### Default Setting

```json
{
    "CharacterNormalizationModes": [
        {
            "Mode": "CNM_AUTO"
        }
    ]
}
```

## Candidate Mode Introductions

### CNM_MORPH

Implement morphological transformations to normalize the characters.

### CNM_AUTO

Lets the library choose a mode automatically.
