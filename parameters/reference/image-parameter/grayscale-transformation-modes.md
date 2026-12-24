---
layout: default-layout
title: GrayscaleTransformationModes - Dynamsoft Capture Vision Parameters
description: Reference for the GrayscaleTransformationModes parameter in Dynamsoft Capture Vision, which controls whether the grayscale image is used as-is (GTM_ORIGINAL) or colour-inverted (GTM_INVERTED) to handle barcodes or text on dark backgrounds.
keywords: GrayscaleTransformationModes, parameter reference, parameter
---


# GrayscaleTransformationModes

Parameter `GrayscaleTransformationModes` are used to control whether or not to invert the color of the grayscale image. Generally, we think of the lighter colors as the background and the darker colors as the target in a grayscale image. However in a few cases it is opposite.

## JSON Structure

**Location in template:**
```
ImageParameterOptions[i]
    └── ApplicableStages[j] (Stage object where Stage = "SST_TRANSFORM_GRAYSCALE")
        └── GrayscaleTransformationModes
```

**Parent object:** [TransformGrayscaleStage](stage-transform-grayscale.md)

**Example:**

```json
{
    "GrayscaleTransformationModes": [
        {
            "Mode": "GTM_ORIGINAL"
        }
    ]
}
```

> [!NOTE]
> - This snippet shows only the `GrayscaleTransformationModes` parameter.
> - To use it, embed this parameter within a [TransformGrayscaleStage](stage-transform-grayscale.md) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

### Mode Arguments

Parameter `GrayscaleTransformationModes` consists of a group of grayscale transformation mode objects. Each grayscale transformation mode object includes a candidate mode and a series of mode arguments. The mode arguments of the grayscale transformation mode object are shown as follows:

<table style = "text-align:left">
    <thead>
        <tr>
            <th nowrap="nowrap">Mode Argument Name</th>
            <th nowrap="nowrap">Mode Argument Summary</th>
        </tr>
    </thead>
    <tr>
        <td rowspan = "3" style="vertical-align:text-top">Mode<br>(Required)</td>
        <td><b>Description</b><br>Specifies a mode for grayscale transformation.</td>
    </tr>
    <tr>
        <td><b>Type</b><br><i>String</i></td>
    </tr>
    <tr>
        <td><b>Candidate Mode List</b><br>GTM_ORIGINAL<br>GTM_INVERTED<br>GTM_AUTO
        </td>
    </tr>
</table>

### Default Setting

If the `GrayscaleTransformationModes` is not configured in your template file, the following settings will be used as the default settings.

#### For Barcode Decoding

```json
{
    "GrayscaleTransformationModes": 
    [
        {
            "Mode": "GTM_ORIGINAL" 
        }
    ]
}
```

#### For Label Recognizing

```json
{
    "GrayscaleTransformationModes": [
        {
            "Mode": "GTM_ORIGINAL"
        },
        {
            "Mode": "GTM_INVERTED" 
        }
    ]
}
```


#### For Document Scanning

```json
{
    "GrayscaleTransformationModes": 
    [
        {
            "Mode": "GTM_ORIGINAL" 
        }
    ]
}
```

## Candidate Mode Introductions

### GTM_ORIGINAL

Keeps the original grayscale.

### GTM_INVERTED

Transforms the image to inverted grayscale.

### GTM_AUTO

Let the library choose automatically for grayscale transformation.

## See Also

- [`AutoDetectColorInversion`]({{ site.dcvb_parameters_reference }}barcode-format-specification/auto-detect-color-inversion.html) - A lighter-weight alternative that detects inverted colors per barcode candidate region during decoding, rather than inverting the entire image. It is configured per barcode format in `BarcodeFormatSpecification` and is more efficient when only certain barcode formats may be inverted.