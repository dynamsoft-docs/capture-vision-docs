---
layout: default-layout
title: TextLineFilteringCondition – Capture Vision TargetROIDef Params
description: Reference for the TextLineFilteringCondition parameter in Dynamsoft Capture Vision, which filters reference objects to those recognized text lines matching specified line numbers and/or a text content regular expression pattern.
keywords: Location
needGenerateH3Content: true
---
# TextLineFilteringCondition

One of the filter conditions. Filter the reference objects with the text line content. The parameter `TextLineFilteringCondition` includes the following child parameters:

<table style = "text-align:left">
    <thead>
        <tr>
            <th nowrap="nowrap">Child Parameter Name</th>
            <th nowrap="nowrap">Child Parameter Summary</th>
        </tr>
    </thead>
    <tr>
        <td rowspan = "5" style="vertical-align:text-top">LineNumbers</td>
        <td><b>Description</b><br>Filter the reference objects by the line numbers.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br><i>String</i>
        </td>
    </tr>
    <tr>
        <td><b>Range</b><br>A string of one or more of the following data, separated by commas:<br>1. One int value which represents a specified line index;<br>2. One Expression, start index and stop index connected with ""-"", which represents a specified line index range.
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>""
        </td>
    </tr>
    <tr>
        <td><b>Remarks</b><br>(1) The value is 1-based.<br>(2) "" represents all lines.<br>(3) Text lines that are not specified are processed with the default settings.<br>(4) If the line number you specified doesn't exist, the library will ignore it.
        </td>
    </tr>
    <tr>
        <td rowspan = "4" style="vertical-align:text-top">LineStringRegExPattern</td>
        <td><b>Description</b><br>Filter the reference objects by the content of the text line with a RegEx string.
        </td>
    </tr>
    <tr>
        <td><b>Type</b><br><i>String</i>
        </td>
    </tr>
    <tr>
        <td><b>Default Value</b><br>""
        </td>
    </tr>
</table>

