---
layout: default-layout
title: SemanticProcessingNameArray - Dynamsoft Capture Vision Parameters
description: Reference for the SemanticProcessingNameArray parameter in the Dynamsoft Capture Vision CaptureVisionTemplate object, which lists the names of SemanticProcessing objects to execute - enabling post-processing code parsing tasks (e.g. VIN or MRZ parsing) after image ROI processing.
keywords: semantic processing, CaptureVisionTemplate
---
# SemanticProcessingNameArray

Parameter `SemanticProcessingNameArray` represents the collection of semantic-processing object names, used to refer to the `SemanticProcessing` objects. It is used to define post-processing code parsing tasks performed on input text/bytes.

## JSON Structure

**Location in template:**
```
CaptureVisionTemplates[i]
    └── SemanticProcessingNameArray
```

**Parent object:** [CaptureVisionTemplate]({{ site.dcvb_parameters_reference }}capture-vision-template/index.html) object

**Example:**

```json
{
    "SemanticProcessingNameArray": ["smp_1"]
}
```

> [!NOTE]
> - This snippet shows only the `SemanticProcessingNameArray` parameter.
> - To use it, embed this parameter within a [CaptureVisionTemplate]({{ site.dcvb_parameters_reference }}capture-vision-template/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

| SemanticProcessingNameArray Parameter Details |
| :----------------------------------- |
| **Type**<br>*String[]* |
| **Range**<br>Each element is the name of a `SemanticProcessing` object. |
| **Default Value**<br>null |
