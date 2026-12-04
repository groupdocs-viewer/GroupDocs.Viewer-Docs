---
id: specify-rendering-options
url: viewer/nodejs-java/specify-rendering-options
title: Specify spreadsheet rendering options
linkTitle: Specify rendering options
weight: 3
description: "This topic describes how to use the GroupDocs.Viewer Node.js API to specify various options for rendering spreadsheet files to HTML, PDF, and image formats."
keywords: excel to pdf, xlsx to pdf, excel to html, worksheet margins, spreadsheet margins
productName: GroupDocs.Viewer for Node.js via Java
hideChildren: False
toc: True
---
GroupDocs.Viewer ships with the [SpreadsheetOptions](#) class that allows you to specify different spreadsheet rendering options. To access these options, use the [getSpreadsheetOptions](#) / [setSpreadsheetOptions](#) methods for one of the following classes (depending on the output file format):

* [HtmlViewOptions](#) 
* [PdfViewOptions](#)
* [PngViewOptions](#)
* [JpgViewOptions](#)

## Set worksheet margins in the output pdf pages

Use the [SpreadsheetOptions.setLeftMargin](#), [setRightMargin](#), [setTopMargin](#) and [setBottomMargin](#) methods to set margins for worksheets in the output pdf. If margins are set to a value less than 0 or not set then the default value will be used.

The following code example demonstrates how to convert an Excel workbook to PDF and set optional margins for worksheets in the output PDF file:

{{< tabs "set-worksheet-margins">}}
{{< tab "JavaScript" >}}
```js
import { Viewer, PdfViewOptions } from '@groupdocs/groupdocs.viewer'
import java from 'java'

const viewer = new Viewer("invoice.xlsx")
const viewOptions = PdfViewOptions("output.pdf")

// Set margins for worksheets in the output pdf pages
viewOptions.getSpreadsheetOptions().setLeftMargin(java.newDouble(0.0))
viewOptions.getSpreadsheetOptions().setRightMargin(java.newDouble(0.5))
viewOptions.getSpreadsheetOptions().setTopMargin(java.newDouble(1.0))
viewOptions.getSpreadsheetOptions().setBottomMargin(java.newDouble(-10.0)) // set to default value

viewer.view(viewOptions)
```
{{< /tab >}}
{{< tab "invoice.xlsx" >}}
{{< tab-text >}}
`invoice.xlsx` is the sample file used in this example. Click [here](/viewer/nodejs-java/_sample_files/rendering-basics/render-spreadsheets/specify-rendering-options/invoice.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.pdf" >}}  
```text
Binary file (PDF, 82 KB)
```
[Download full output](/viewer/nodejs-java/_output_files/rendering-basics/render-spreadsheets/specify-rendering-options/SetWorksheetMargins/output.pdf)
{{< /tab >}}
{{< /tabs >}}
