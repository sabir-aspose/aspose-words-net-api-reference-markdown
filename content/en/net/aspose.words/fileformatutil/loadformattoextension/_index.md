---
title: "LoadFormatToExtension"
second_title: "Aspose.Words for .NET"
description: "Transform load format values into file extensions effortlessly with FileFormatUtil's LoadFormatToExtension method. Get accurate, lowercase extensions with ease!"
type: docs
url: "/net/aspose.words/fileformatutil/loadformattoextension/"
source_url: "https://reference.aspose.com/words/net/aspose.words/fileformatutil/loadformattoextension/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:49+00:00"
---
## FileFormatUtil.LoadFormatToExtension method {#fileformatutilloadformattoextension-method}

Converts a load format enumerated value into a file extension. The returned extension is a lower-case string with a leading dot.

```csharp
public static string LoadFormatToExtension(LoadFormat loadFormat)
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when cannot convert. |

## Remarks {#remarks}

The WordML value is converted to “.wml”.

## Examples {#examples}

Shows how to use the FileFormatUtil methods to detect the format of a document.

```csharp
// Load a document from a file that is missing a file extension, and then detect its file format.
using (FileStream docStream = File.OpenRead(MyDir + "Word document with missing file extension"))
{
    FileFormatInfo info = FileFormatUtil.DetectFileFormat(docStream);
    LoadFormat loadFormat = info.LoadFormat;

    Assert.That(loadFormat, Is.EqualTo(LoadFormat.Doc));

    // Below are two methods of converting a LoadFormat to its corresponding SaveFormat.
    // 1 -  Get the file extension string for the LoadFormat, then get the corresponding SaveFormat from that string:
    string fileExtension = FileFormatUtil.LoadFormatToExtension(loadFormat);
    SaveFormat saveFormat = FileFormatUtil.ExtensionToSaveFormat(fileExtension);

    // 2 -  Convert the LoadFormat directly to its SaveFormat:
    saveFormat = FileFormatUtil.LoadFormatToSaveFormat(loadFormat);

    // Load a document from the stream, and then save it to the automatically detected file extension.
    Document doc = new Document(docStream);

    Assert.That(FileFormatUtil.SaveFormatToExtension(saveFormat), Is.EqualTo(".doc"));

    doc.Save(ArtifactsDir + "File.SaveToDetectedFileFormat" + FileFormatUtil.SaveFormatToExtension(saveFormat));
}
```

### See Also {#see-also}

* enum [LoadFormat](../../loadformat/)
* class [FileFormatUtil](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
