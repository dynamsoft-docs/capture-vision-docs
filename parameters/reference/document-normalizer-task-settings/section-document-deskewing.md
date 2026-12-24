---
layout: default-layout
title: DocumentDeskewingSection - Dynamsoft Document Normalizer Parameters
description: The DocumentDeskewingSection corrects perspective distortion by deskewing the document.
keywords: DocumentDeskewingSection
---

# DocumentDeskewingSection

`DocumentDeskewingSection` corrects perspective distortion by deskewing the document. In JSON, it is represented as a Section object with `"Section": "ST_DOCUMENT_DESKEWING"`.

## JSON Structure

**Location in template:**
```
DocumentNormalizerTaskSettingOptions[i]
    └── SectionArray[j] (Section object where Section = "ST_DOCUMENT_DESKEWING")
```

**Parent object:** [SectionArray]({{ site.dcvb_parameters_reference }}document-normalizer-task-settings/section-array.html)

**Example:**

```json
{
    "Section": "ST_DOCUMENT_DESKEWING",
    "ImageParameterName": "ip_ddnDefault",
    "StageArray": [
        {
            "Stage": "SST_DESKEW_IMAGE"
        }
    ]
}
```

> [!NOTE]
> - This snippet shows a Section object configured for document deskewing.
> - To use it, add this object to the [SectionArray]({{ site.dcvb_parameters_reference }}document-normalizer-task-settings/section-array.html) of a [DocumentNormalizerTaskSetting]({{ site.dcvb_parameters_reference }}document-normalizer-task-settings/index.html).
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameters

### Section

Specifies the section type. Fixed value: `ST_DOCUMENT_DESKEWING`.

### ImageParameterName

Specifies the name of an [ImageParameter]({{ site.dcvb_parameters_reference }}image-parameter/index.html) object to apply in the stages of this section.

| Parameter Details |
| :------------- |
| **Type**<br>*string* |
| **Range**<br>Must be the name of an [ImageParameter]({{ site.dcvb_parameters_reference }}image-parameter/index.html) object defined under `ImageParameterOptions` |
| **Default Value**<br>The built-in `ImageParameter` object `ip_ddnDefault`. An empty string is not valid. |

### StageArray

Specifies the stage objects within this section. The `DocumentDeskewingSection` consists of the following stages:

| Stage | Description |
|-------|-------------|
| [DeskewImageStage](./stage-deskew-image.md) (`SST_DESKEW_IMAGE`) | Deskews the quadrilateral to transform it into a rectangle. |

