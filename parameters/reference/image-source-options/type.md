---
layout: default-layout
title: Type - Dynamsoft Capture Vision Parameters
description: Reference for the Type parameter in the Dynamsoft Capture Vision ImageSource object, which specifies the image source type (IST_DIRECTORY_FETCHER, IST_CAMERA_ENHANCER, or IST_SCANNER_CONNECTOR) so CVR can create the correct image source instance.
keywords: Type, ISA
---
# Type

Parameter `Type` indicates the type of the `ImageSource` object, which helps CVR create the correct type of image source.

## JSON Structure

**Location in template:**
```
ImageSourceOptions
    └── Type
```

**Parent object:** [ImageSource]({{ site.dcvb_parameters_reference }}image-source-options/index.html) object

**Example:**

```json
{
    "Type": "IST_DIRECTORY_FETCHER"
}
```

> [!NOTE]
> - This snippet shows only the `Type` parameter.
> - To use it, embed this parameter within an [ImageSource]({{ site.dcvb_parameters_reference }}image-source-options/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

| Type Parameter Details |
| :--------------------- |
| **Description**<br>Define the type of ImageSource. |
| **Type**<br>*String* |
| **Value range**<br>One of the ImageSourceType as a string.<br>IST_DIRECTORY_FETCHER<br>IST_CAMERA_ENHANCER<br>IST_SCANNER_CONNECTOR |
| **Default Value**<br>It must be a mandatory setting value. |
