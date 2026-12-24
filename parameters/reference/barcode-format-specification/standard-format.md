---
layout: default-layout
title: StandardFormat - Dynamsoft Barcode Reader Parameters
description: The parameter StandardFormat of Dynamsoft Barcode Reader defines the standard barcode format.
keywords: StandardFormat , parameter reference, parameter
---

# StandardFormat

`StandardFormat` defines the standard barcode format.

## JSON Structure

**Location in template:**
```
BarcodeFormatSpecificationOptions[i]
    └── StandardFormat
```

**Parent object:** [BarcodeFormatSpecification]({{ site.dcvb_parameters_reference }}barcode-format-specification/index.html) object

**Example:**

```json
{
    "StandardFormat": "BF_CODE_128"
}
```

> [!NOTE]
> - This snippet shows only the `StandardFormat` parameter.
> - To use it, embed this parameter within a [BarcodeFormatSpecification]({{ site.dcvb_parameters_reference }}barcode-format-specification/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

The structure of the`StandardFormat` is shown as follows:

| StandardFormat  Parameter Details |
| :--------------------------------- |
| **Type**<br>*string* |
| **Range**<br>A string value from the `BarcodeFormat` enumeration, excluding combined values (BF_ALL, BF_DEFAULT, BF_ONED, BF_GS1_DATABAR, BF_POSTALCODE, BF_PHARMACODE). |
| **Default Value**<br> ""|

**Remarks**

`BarcodeFormat` enumeration for all supported barcode formats:

{%- include barcode-format.md -%}