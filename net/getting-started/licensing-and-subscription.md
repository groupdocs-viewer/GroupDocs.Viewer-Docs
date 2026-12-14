---
id: licensing-and-evaluation
url: viewer/net/licensing-and-evaluation
title: Licensing and evaluation
weight: 6
keywords: free, free trial, evaluation, groupdocs.viewer
description: "GroupDocs.Viewer provides different plans for purchasing or offers a Free Trial and a 30-day Temporary License for evaluation."
productName: GroupDocs.Viewer for .NET
hideChildren: False
toc: True
aliases:
    - /viewer/net/licensing-and-subscription/
---
To study the system, you may want quick access to the API. To make this easier, GroupDocs.Viewer provides different plans for purchase and offers a Free Trial and a 30-day Temporary License for evaluation.

{{< alert style="info" >}}

Note that there are a number of general policies and practices that guide you on how to evaluate, properly license, and purchase our products. You can find them in the [Purchase Policies and FAQ](https://purchase.groupdocs.com/policies) section.

{{< /alert >}}

## How to Evaluate GroupDocs.Viewer

You can also try GroupDocs.Viewer without buying a license.

### Free Trial

The evaluation version is identical to the purchased one; it becomes licensed once you set the license. You can set the license using methods described in the following sections of this article.

The evaluation version has the following limitations:

- Rendering is limited to the first 2 pages.
- Trial badges are added to the top of a rendered page.

### Temporary License

If you want to test GroupDocs.Viewer without the limitations of the trial version,   request a 30-day Temporary License. For details, see the [Get a Temporary License](https://purchase.groupdocs.com/temporary-license) page.

## Purchased License

After buying, apply the license file or include it as an embedded resource. 

License needs to be set:
- Only once per application domain
- Before using any other GroupDocs.Viewer classes
    
### License Applying Options

Licenses can be applied from different locations:

*   Explicit path
*   The folder containing the _GroupDocs.Viewer.dll_ file
*   The folder containing the assembly that called _GroupDocs.Viewer.dll_
*   The folder containing the entry assembly (your _.exe_)
*   As a Metered License that allows you to pay for your usage. For details, see the [Metered Licensing FAQ](https://purchase.groupdocs.com/faqs/licensing/metered/).
*   As an embedded resource
When you reference _GroupDocs.Viewer.dll_ in the application, the library is copied to your output directory (unless **Copy Local** in the properties for that entry is set to false). The easiest way to set a license is often to place the license file in the same folder as _GroupDocs.Viewer.dll_ and specify just the filename without the path.

Use the [SetLicense](https://reference.groupdocs.com/viewer/net/groupdocs.viewer/license/setlicense/) method to license a component.

Calling `SetLicense` multiple times is not harmful, it simply wastes processor time.

Calling [SetMeteredKey](https://reference.groupdocs.com/viewer/net/groupdocs.viewer/metered/setmeteredkey/) multiple times is not harmful either but wastes processor time and can accumulate consumption improperly.

#### Apply the License

After obtaining the license, set it. This section explains how to do this. When developing your application, call the `SetLicense` method in your startup code before using the GroupDocs.Viewer classes.

##### Set a License from a File

The following code snippet shows how to set a license from file:

{{< tabs "licensing-apply-from-file">}}
{{< tab "C#" >}}

```csharp
using System.IO;
using GroupDocs.Viewer;
// ...

string licensePath = "GroupDocs.Viewer.lic";
if (File.Exists(licensePath))
{
    License license = new License();
    license.SetLicense(licensePath);
}

```

{{< /tab >}}
{{< tab "VB.NET">}}
```vb
Imports System.IO
Imports GroupDocs.Viewer
' ...

Module Program
    Sub Main(args As String())
        Dim licensePath As String = "GroupDocs.Viewer.lic"
        If File.Exists(licensePath) Then
            Dim license As License = New License()
            license.SetLicense(licensePath)
        End If
    End Sub
End Module
```
{{< /tab >}}
{{< /tabs >}}

##### Set a License from a Stream

The following code snippet shows how to set a license from a stream:

{{< tabs "licensing-apply-from-stream">}}
{{< tab "C#" >}}

```csharp
using System.IO;
using GroupDocs.Viewer;
// ...

string licensePath = "GroupDocs.Viewer.lic";
if (File.Exists(licensePath))
{
    using (FileStream fileStream = File.OpenRead(licensePath))
    {
        License license = new License();
        license.SetLicense(fileStream);
    }
}
```

{{< /tab >}}
{{< tab "VB.NET">}}
```vb
Imports System.IO
Imports GroupDocs.Viewer
' ...

Module Program
    Sub Main(args As String())
        Dim licensePath As String = "GroupDocs.Viewer.lic"
        If File.Exists(licensePath) Then
            Using fileStream As FileStream = File.OpenRead(licensePath)
                Dim license As License = New License()
                license.SetLicense(fileStream)
            End Using
        End If
    End Sub
End Module
```
{{< /tab >}}
{{< /tabs >}}

#### Apply Metered License

You can set the [Metered](https://reference.groupdocs.com/net/viewer/groupdocs.viewer/metered) license as an alternative to license file. It is useful for the customers who want to be billed based on the usage of the API features. For more details, please refer to [Metered Licensing FAQ](https://purchase.groupdocs.com/faqs/licensing/metered).

The following code snippet shows how to use the metered license:

{{< tabs "licensing-apply-metered-license">}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Viewer;
// ...

string publicKey = ""; // Your public license key
string privateKey = ""; // Your private license key

if (String.IsNullOrEmpty(publicKey) || String.IsNullOrEmpty(privateKey))
{
    return;
}

Metered metered = new Metered();
metered.SetMeteredKey(publicKey, privateKey);

// Get amount (MB) consumed
decimal amountConsumed = GroupDocs.Viewer.Metered.GetConsumptionQuantity();
Console.WriteLine("Amount (MB) consumed: " + amountConsumed);

// Get count of credits consumed
decimal creditsConsumed = GroupDocs.Viewer.Metered.GetConsumptionCredit();
Console.WriteLine("Credits consumed: " + creditsConsumed);
```
{{< /tab >}}
{{< tab "VB.NET">}}
```vb
Imports System
Imports GroupDocs.Viewer
' ...

Module Program
    Sub Main(args As String())
        Dim publicKey As String = "" ' Your public license key
        Dim privateKey As String = "" ' Your private license key

        If String.IsNullOrEmpty(publicKey) OrElse String.IsNullOrEmpty(privateKey) Then
            Return
        End If

        Dim metered As Metered = New Metered()
        metered.SetMeteredKey(publicKey, privateKey)
    
        ' Get amount (MB) consumed
        Dim amountConsumed As Decimal = GroupDocs.Viewer.Metered.GetConsumptionQuantity()
        Console.WriteLine("Amount (MB) consumed: " & amountConsumed.ToString())
    
        ' Get count of credits consumed
        Dim creditsConsumed As Decimal = GroupDocs.Viewer.Metered.GetConsumptionCredit()
        Console.WriteLine("Credits consumed: " & creditsConsumed.ToString())
    End Sub
End Module
```
{{< /tab >}}
{{< /tabs >}}

#### Apply License from an Embedded Resource

Instead of using a license file, you can install the license as an embedded resource. To do this, add a license to the project and specify the license name in the `SetLicense` method without specifying the full path to this file.

{{< alert style="info" >}}
To use the embedded license, add it to your project and set the **Build Action** property of this file to "Embedded Resource". Ensure that the license name in the embedded resources matches the string parameter of the `SetLicense` method.
{{< /alert >}}

The following code snippet shows how to use the embedded license:

{{< tabs "licensing-apply-from-embedded-resource">}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Viewer;
// ...

string embedded = ""; //Your embedded resource
if (!String.IsNullOrEmpty(embedded))
{
    License license = new License();
    license.SetLicense(embedded);
}
```
{{< /tab >}}
{{< tab "VB.NET">}}
```vb
Imports System
Imports GroupDocs.Viewer
' ...

Module Program
    Sub Main(args As String())
        Dim embedded As String = "" 'Your embedded resource
        If Not String.IsNullOrEmpty(embedded) Then
            Dim license As License = New License()
            license.SetLicense(embedded)
        End If
    End Sub
End Module
```
{{< /tab >}}
{{< /tabs >}}

### Changing the License File Name

You do not have to name the license file "GroupDocs.Viewer.lic". Feel free to rename it as you prefer, and use that name when setting the license in your application.

### "Cannot find license filename" Exception

When you buy and download a license from the GroupDocs website, the license file is named "GroupDocs.Viewer.lic." Download it using your browser. Sometimes, browsers recognize it as XML and add the .xml extension, making the full file name "GroupDocs.Viewer.lic.XML" on your computer.

If Microsoft Windows is set to hide file extensions (which is the default in most installations), the license file will show as "GroupDocs.Viewer.lic" in Windows Explorer. You might assume this is the actual file name and call the `SetLicense` method with "GroupDocs.Viewer.lic", but there is no such file, leading to an exception.

To fix this issue, rename the file to remove the hidden .xml extension. Additionally, we suggest disabling the **Hide extensions** option in Microsoft Windows.

