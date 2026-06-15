---
title: "IgnoreOleData"
second_title: "Aspose.Words for .NET"
description: "Discover how the LoadOptions IgnoreOleData property enhances your data handling by allowing you to control OLE data processing. Optimize your workflow today!"
type: docs
url: "/net/aspose.words.loading/loadoptions/ignoreoledata/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/ignoreoledata/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:03+00:00"
---
## LoadOptions.IgnoreOleData property {#loadoptionsignoreoledata-property}

Specifies whether to ignore the OLE data.

```csharp
public bool IgnoreOleData { get; set; }
```

## Remarks {#remarks}

Ignoring OLE data may reduce memory consumption and increase performance without data lost in a case when destination format does not support OLE objects.

The default value is `false`.

## Examples {#examples}

Shows how to ingore OLE data while loading.

```csharp
// Ignoring OLE data may reduce memory consumption and increase performance
// without data lost in a case when destination format does not support OLE objects.
LoadOptions loadOptions = new LoadOptions() { IgnoreOleData = true };
Document doc = new Document(MyDir + "OLE objects.docx", loadOptions);

doc.Save(ArtifactsDir + "LoadOptions.IgnoreOleData.docx");
```

### See Also {#see-also}

* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
