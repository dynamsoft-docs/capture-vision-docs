---
layout: default-layout
title: RegionPredetectionSection - Dynamsoft Barcode Reader Parameters
description: The RegionPredetectionSection identifies regions of interest (ROIs) for subsequent barcode localization processing.
keywords: RegionPredetectionSection
---

# RegionPredetectionSection

`RegionPredetectionSection` identifies regions of interest (ROIs), allowing subsequent processing to ignore other parts of the image. In JSON, it is represented as a Section object with `"Section": "ST_REGION_PREDETECTION"`.

## JSON Structure

**Location in template:**
```
BarcodeReaderTaskSettingOptions[i]
    └── SectionArray[j] (Section object where Section = "ST_REGION_PREDETECTION")
```

**Parent object:** [SectionArray]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/section-array.html)

**Example:**

```json
{
    "Section": "ST_REGION_PREDETECTION",
    "ImageParameterName": "ip_dbrDefault",
    "StageArray": [
        {
            "Stage": "SST_PREDETECT_REGIONS"
        }
    ]
}
```

> [!NOTE]
> - This snippet shows a Section object configured for region predetection.
> - To use it, add this object to the [SectionArray]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/section-array.html) of a [BarcodeReaderTaskSetting]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/index.html).
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameters

### Section

Specifies the section type. Fixed value: `ST_REGION_PREDETECTION`.

### ImageParameterName

Specifies the name of an [ImageParameter]({{ site.dcvb_parameters_reference }}image-parameter/index.html) object to apply in the stages of this section.

| Parameter Details |
| :------------- |
| **Type**<br>*string* |
| **Range**<br>Must be the name of an [ImageParameter]({{ site.dcvb_parameters_reference }}image-parameter/index.html) object defined under `ImageParameterOptions` |
| **Default Value**<br>The built-in `ImageParameter` object `ip_default`. An empty string is not valid. |

### StageArray

Specifies the stage objects within this section. The `RegionPredetectionSection` consists of the following stages:

| Stage | Description |
|-------|-------------|
| [PredetectRegionsStage]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/stage-predetect-regions.html) (`SST_PREDETECT_REGIONS`) | Identifies potential barcode regions before the main detection process. |

