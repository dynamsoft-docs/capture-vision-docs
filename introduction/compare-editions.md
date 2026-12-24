---
layout: default-layout
title: Compare Editions - Dynamsoft Capture Vision
description: This page compares the editions of Dynamsoft Capture Vision and the platforms that each edition supports.
keywords: editions, supported platforms, system requirements
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Compare the Editions of Dynamsoft Capture Vision

Dynamsoft Capture Vision (DCV) has editions for web, mobile, server, and desktop development. The following tables show the platforms that each edition supports. For the supported versions of operating systems, browsers, and development tools, follow the link in the "Requirements" column. For the JavaScript, React Native, and Flutter editions, this link opens the documentation of Dynamsoft Barcode Reader.

## Web (Client Side)

| Edition | Supported Browsers | Requirements |
| :--- | :--- | :--- |
| [JavaScript]({{ site.dcvb_js }}) | Chrome, Firefox, Edge, Safari | [JavaScript requirements](https://www.dynamsoft.com/faq/barcode-reader/web/capabilities/system-requirement.html) |

## Mobile

| Edition | Supported Platforms | Requirements |
| :--- | :--- | :--- |
| [Android]({{ site.dcvb_android }}) | Android | [Android requirements]({{ site.dcvb_android }}#system-requirements) |
| [iOS]({{ site.dcvb_ios }}) | iOS | [iOS requirements]({{ site.dcvb_ios }}#system-requirements) |
| [MAUI]({{ site.dcvb_maui }}) | Android, iOS | [MAUI requirements]({{ site.dcvb_maui }}#system-requirements) |
| [React Native]({{ site.dcvb_react_native }}) | Android, iOS | [React Native requirements](https://www.dynamsoft.com/barcode-reader/docs/mobile/programming/react-native/user-guide.html#system-requirements) |
| [Flutter]({{ site.dcvb_flutter }}) | Android, iOS | [Flutter requirements](https://www.dynamsoft.com/barcode-reader/docs/mobile/programming/flutter/index.html#system-requirements) |

## Server / Desktop

This table shows the processor architectures that each edition supports on each operating system. A dash (-) means that the edition does not support the operating system.

| Edition | Windows | Linux | macOS | Requirements |
| :--- | :--- | :--- | :--- | :--- |
| [Python]({{ site.dcvb_python }}) | x64 | x64, ARM64 | x64, Apple Silicon | [Python requirements]({{ site.dcvb_python }}#system-requirements) |
| [.NET]({{ site.dcvb_dotnet }}) | x64, x86 | x64 | - | [.NET requirements]({{ site.dcvb_dotnet }}#system-requirements) |
| [C++]({{ site.dcvb_cpp }}) | x64, x86 | x64, ARM64 | x64, Apple Silicon | [C++ requirements]({{ site.dcvb_cpp }}#system-requirements) |
| [Java]({{ site.dcvb_java }}) | x64, x86 | x64, ARM64 | x64, Apple Silicon | [Java requirements]({{ site.dcvb_java }}#system-requirements) |
| [Node.js](https://www.npmjs.com/package/dynamsoft-capture-vision-for-node) | x64, x86 | x64, ARM64 | x64, Apple Silicon | [Node.js requirements](https://www.npmjs.com/package/dynamsoft-capture-vision-for-node) |

- The standard C++ package includes the macOS libraries from version 3.6.6000.
- The Node.js edition does not have a page in this documentation. Read the README of the [package](https://www.npmjs.com/package/dynamsoft-capture-vision-for-node) and the [Node.js samples](https://github.com/Dynamsoft/capture-vision-nodejs-samples).

## MRZ Scanner

MRZ Scanner 3.6.2000 requires iOS 16 or higher on iOS. Dynamsoft Capture Vision requires iOS 13 or higher.

| Edition | MRZ Scanner Guide |
| :--- | :--- |
| JavaScript | [JavaScript guide](https://www.dynamsoft.com/mrz-scanner/docs/web/guides/mrz-scanner.html) |
| Android | [Android guide](https://www.dynamsoft.com/mrz-scanner/docs/mobile/programming/android/user-guide/) |
| iOS | [iOS guide](https://www.dynamsoft.com/mrz-scanner/docs/mobile/programming/ios/user-guide/) |
| MAUI | [MAUI guide](https://www.dynamsoft.com/mrz-scanner/docs/mobile/programming/maui/user-guide/) |
| React Native | [React Native guide](https://www.dynamsoft.com/mrz-scanner/docs/mobile/programming/react-native/user-guide/) |
| Flutter | [Flutter guide](https://www.dynamsoft.com/mrz-scanner/docs/mobile/programming/flutter/user-guide/) |
| Python | [Python guide]({{ site.dcvb_python }}user-guide/mrz-scanner.html) |
| .NET | [.NET guide]({{ site.dcvb_dotnet }}user-guide/mrz-scanner.html) |
| C++ | [C++ guide]({{ site.dcvb_cpp }}user-guide/mrz-scanner.html) |
| Java | No guide is available. See the [MRZScanner sample](https://github.com/Dynamsoft/capture-vision-java-samples/tree/main/Samples/MRZScanner). |

## Frameworks Without a Current Edition

- Dynamsoft does not provide an official edition for Capacitor, Ionic, or Electron.
- The Xamarin.Forms and Cordova editions are archived. Their documentation remains available for [Xamarin.Forms](https://www.dynamsoft.com/capture-vision/docs-archive/mobile/programming/xamarin/) and [Cordova](https://www.dynamsoft.com/capture-vision/docs-archive/mobile/programming/cordova/).
