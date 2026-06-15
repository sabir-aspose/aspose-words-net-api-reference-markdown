---
title: "HasMacros"
second_title: "Aspose.Words for .NET"
description: "Discover if your document includes VBA macros with the FileFormatInfo HasMacros property. Ensure document security and functionality today!"
type: docs
url: "/net/aspose.words/fileformatinfo/hasmacros/"
source_url: "https://reference.aspose.com/words/net/aspose.words/fileformatinfo/hasmacros/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:42+00:00"
---
## FileFormatInfo.HasMacros property {#fileformatinfohasmacros-property}

Returns `true` if this document contains a VBA macros.

```csharp
public bool HasMacros { get; }
```

## Examples {#examples}

Shows how to check VBA macro presence without loading document.

```csharp
FileFormatInfo fileFormatInfo = FileFormatUtil.DetectFileFormat(MyDir + "Macro.docm");
Assert.That(fileFormatInfo.HasMacros, Is.True);
```

### See Also {#see-also}

* class [FileFormatInfo](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
