---
layout: default-layout
title: DictionaryCorrectionThresholds - Dynamsoft Label Recognizer Parameters
description: Reference for the DictionaryCorrectionThresholds parameter in Dynamsoft Label Recognizer, which defines an array of word-length ranges (MinWordLength, MaxWordLength) each with a maximum allowed error count (Threshold) for dictionary-based spell correction of recognized text.
keywords: user dictionary, text correction
---

# DictionaryCorrectionThresholds

Parameter `DictionaryCorrectionThresholds` sets the threshold of dictionary error correction.

## JSON Structure

**Location in template:**

```
LabelRecognizerTaskSettingOptions[i]
    └── SectionArray[j] (Section object)
        └── StageArray[k] (Stage object where Stage = "SST_RECOGNIZE_RAW_TEXT_LINES")
            └── DictionaryCorrectionThresholds
```

**Parent object:** [RecognizeRawTextLinesStage]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/stage-recognize-raw-text-lines.html)

**Example:**

```json
{
    "DictionaryCorrectionThresholds": [
        {
            "MinWordLength": 3,
            "MaxWordLength": 5,
            "Threshold": 1
        },
        {
            "MinWordLength": 6,
            "MaxWordLength": 10,
            "Threshold": 2
        },
        {
            "MinWordLength": 11,
            "Threshold": 3
        }
    ]
}
```

> [!NOTE]
> - This snippet shows only the `DictionaryCorrectionThresholds` parameter.
> - To use it, embed this parameter within a [RecognizeRawTextLinesStage]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/stage-recognize-raw-text-lines.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

**Remarks**

- It supports segmentation threshold.
- It works together with the [DictionaryPath](dictionary-path.md) parameter to perform error correction during the recognition process.

## Parameter Details

Parameter `DictionaryCorrectionThresholds` consists of a group of dictionary correction threshold objects. Each threshold object includes a series of child parameters.

### Child Parameter Summary

<table style = "text-align:left">
    <thead>
        <tr>
            <th>Child Parameter Name</th>
            <th>Child Parameter Summary</th>
        </tr>
    </thead>
    <tr>
        <td rowspan = "4" style="vertical-align:text-top">MinWordLength<br>(Optional)</td>
        <td><b>Description</b><br>
            The minimum value of word length.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            int
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>
            [3,0x7fffffff]
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            3
        </td>
    </tr>
    <tr>
        <td rowspan = "5" style="vertical-align:text-top">MaxWordLength<br>(Optional)</td>
        <td><b>Description</b><br>
            The maximum value of word length.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            int
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>
            [3,0x7fffffff]
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            256
        </td>
    </tr>
    <tr>
        <td><b>Remarks</b><br>
            MaxWordLength >= MinWordLength<br>
        </td>
    </tr>
    <tr>
        <td rowspan = "5" style="vertical-align:text-top">Threshold<br>(Optional)</td>
        <td><b>Description</b><br>
            The maximum number of correctable characters per word.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br>
            int
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>
            [1,0x7fffffff]
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>
            1
        </td>
    </tr>
</table>

### Default Setting

If the parameter `DictionaryCorrectionThresholds` is not included in your template file, the following setting will be used.

```json
{
    "DictionaryCorrectionThresholds" : 
    [
        {
            "MaxWordLength" : 256,
            "MinWordLength" : 3,
            "Threshold" : 1
        }
    ]
}
```

If any of `MaxWordLength`, `MinWordLength` or `Threshold` is missing in your dictionary correction threshold object, the default values of the child parameters will be used.
