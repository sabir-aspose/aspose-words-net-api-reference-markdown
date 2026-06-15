---
title: "ChmLoadOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the ChmLoadOptions constructor for seamless initialization. Set default values effortlessly and enhance your application's performance today!"
type: docs
url: "/net/aspose.words.loading/chmloadoptions/chmloadoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/chmloadoptions/chmloadoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:38+00:00"
---
## ChmLoadOptions constructor {#chmloadoptions-constructor}

Initializes a new instance of this class with default values.

```csharp
public ChmLoadOptions()
```

## Examples {#examples}

Shows how to resolve URLs like “ms-its:myfile.chm::/index.htm”.

```csharp
// Our document contains URLs like "ms-its:amhelp.chm::....htm", but it has a different name,
// so file links don't work after saving it to HTML.
// We need to define the original filename in 'ChmLoadOptions' to avoid this behavior.
ChmLoadOptions loadOptions = new ChmLoadOptions { OriginalFileName = "amhelp.chm" };

Document doc = new Document(new MemoryStream(File.ReadAllBytes(MyDir + "Document with ms-its links.chm")),
    loadOptions);

doc.Save(ArtifactsDir + "ExChmLoadOptions.OriginalFileName.html");
```

### See Also {#see-also}

* class [ChmLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
