---
layout: default-layout
title: CodeSpecifications - Dynamsoft Capture Vision Parameter Reference
description: Reference for the CodeSpecifications parameter in the Dynamsoft Capture Vision CodeParserTaskSetting object, which specifies the names of CodeSpecification files (e.g. "VIN", "MRTD_TD1_ID") to use for parsing recognized codes.
noTitleIndex: true
---
# CodeSpecifications

Parameter `CodeSpecifications` specifies the names of the `CodeSpecification` files used for code parsing.

## JSON Structure

**Location in template:**
```
CodeParserTaskSettingOptions[i]
    └── CodeSpecifications
```

**Parent object:** [CodeParserTaskSetting]({{ site.dcvb_parameters_reference }}code-parser-task-settings/index.html) object

**Example:**

```json
{
    "CodeSpecifications" : ["VIN"]
}
```

> [!NOTE]
> - This snippet shows only the `CodeSpecifications` parameter.
> - To use it, embed this parameter within a [CodeParserTaskSetting]({{ site.dcvb_parameters_reference }}code-parser-task-settings/index.html) object.
> - For the complete JSON structure, see:
>   - [Full JSON Structure]({{ site.dcvb_parameters_reference }}index.html#full-json-structure)
>   - [Minimal Valid JSON]({{ site.dcvb_parameters_reference }}index.html#minimal-valid-json-example)

## Parameter Details

| CodeSpecifications Parameter Details |
| :------------- |
| **Type**<br>*string array* |
| **Range**<br>Any valid string |
| **Default Value**<br>[] |

**Remarks**

- The default value, [], means all `CodeSpecification` files under the default resources path will be used.
- A `CodeSpecification` is a file named as [Name].dcpres which defines the fields and parsing rules for a specific code type.
- Currently supported values:
    * MRTD_TD1_ID
    * MRTD_TD2_ID
    * MRTD_TD2_VISA
    * MRTD_TD3_PASSPORT
    * MRTD_TD3_VISA
    * MRTD_TD2_FRENCH_ID
    * AAMVA_DL_ID
    * AAMVA_DL_ID_WITH_MAG_STRIPE
    * SOUTH_AFRICA_DL
    * AADHAAR
    * VIN
    * GS1_AI
