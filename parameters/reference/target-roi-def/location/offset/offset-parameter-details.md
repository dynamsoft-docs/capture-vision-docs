---
layout: default-layout
title: Offset Parameter Details – Capture Vision TargetROIDef Guide
description: Detailed reference for the Offset sub-parameters in Dynamsoft Capture Vision, covering ReferenceObjectOriginIndex, ReferenceObjectType, MeasuredByPercentage, and the four corner point parameters (FirstPoint through FourthPoint) that define the ROI quadrilateral.
keywords: Location
needGenerateH3Content: true
---
# Offset Parameter Details

## ReferenceObjectOriginIndex

Defines which point of the reference object will be set as the origin of the coordinate system.

| ReferenceObjectOriginIndex Parameter Details |
| :------------------- |
| **Type**<br>*int* |
| **Value Range**<br>[0,3] |
| **Default Value**<br>0 |

## ReferenceObjectType

Defines which coordinate system to use when configuring offset parameters based on the reference objects.

| ReferenceObjectType Parameter Details |
| :------------------- |
| **Type**<br>*String* |
| **Value Range**<br>"ROT_ATOMIC_OBJECT" or "ROT_WHOLE_IMAGE" |
| **Default Value**<br>"ROT_ATOMIC_OBJECT" |

## MeasuredByPercentage

Sets whether or not to use percentage to measure the points' coordinates.

| MeasuredByPercentage Parameter Details |
| :------------------- |
| **Type**<br>*int* |
| **Range**<br>0 or 1 |
| **Default Value**<br>1 |
| **Remarks**<br>0: not by percentage <br>1: by percentage |

## FirstPoint

Specifies the top-left vertex of the ROI with two possible expression forms:

* `[X, Y]`: Represents the coordinates on the x and y axes. The expression in percentage for x and y is determined by parameter `MeasuredByPercentage`.
* `[X, Y, MeasuredXByPercentage, MeasuredYByPercentage]`: Includes independent control over whether the values for x and y are expressed in percentage. `MeasuredXByPercentage` determines if the x-value is in percentage, and `MeasuredYByPercentage` controls the y-value.

| FirstPoint Parameter Details |
| :------------------- |
| **Type**<br>*int[2]* or *int[4]* |
| **Default Value**<br>[0, 0], measured by percentage |

## SecondPoint

Specifies the top-right vertex of the ROI with two possible expression forms:

* `[X, Y]`: Represents the coordinates on the x and y axes. The expression in percentage for x and y is determined by parameter `MeasuredByPercentage`.
* `[X, Y, MeasuredXByPercentage, MeasuredYByPercentage]`: Includes independent control over whether the values for x and y are expressed in percentage. `MeasuredXByPercentage` determines if the x-value is in percentage, and `MeasuredYByPercentage` controls the y-value.

| SecondPoint Parameter Details |
| :------------------- |
| **Type**<br>*int[2]* or *int[4]* |
| **Default Value**<br>[100, 0], measured by percentage |

## ThirdPoint

Specifies the bottom-right vertex of the ROI with two possible expression forms:

* `[X, Y]`: Represents the coordinates on the x and y axes. The expression in percentage for x and y is determined by parameter `MeasuredByPercentage`.
* `[X, Y, MeasuredXByPercentage, MeasuredYByPercentage]`: Includes independent control over whether the values for x and y are expressed in percentage. `MeasuredXByPercentage` determines if the x-value is in percentage, and `MeasuredYByPercentage` controls the y-value.

| ThirdPoint Parameter Details |
| :------------------- |
| **Type**<br>*int[2]* or *int[4]* |
| **Default Value**<br>[100, 100], measured by percentage |

## FourthPoint

Specifies the bottom-left vertex of the ROI with two possible expression forms:

* `[X, Y]`: Represents the coordinates on the x and y axes. The expression in percentage for x and y is determined by parameter `MeasuredByPercentage`.
* `[X, Y, MeasuredXByPercentage, MeasuredYByPercentage]`: Includes independent control over whether the values for x and y are expressed in percentage. `MeasuredXByPercentage` determines if the x-value is in percentage, and `MeasuredYByPercentage` controls the y-value.

| FourthPoint Parameter Details |
| :------------------- |
| **Type**<br>*int[2]* or *int[4]* |
| **Default Value**<br>[0, 100], measured by percentage |
