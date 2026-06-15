---
title: "SaveFormatToLoadFormat"
second_title: "Aspose.Words for .NET"
description: "Effortlessly convert SaveFormat to LoadFormat with the FileFormatUtil method. Simplify file management and enhance compatibility today!"
type: docs
url: "/net/aspose.words/fileformatutil/saveformattoloadformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words/fileformatutil/saveformattoloadformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:51+00:00"
---
## FileFormatUtil.SaveFormatToLoadFormat method {#fileformatutilsaveformattoloadformat-method}

Converts a [`SaveFormat`](../../saveformat/) value to a [`LoadFormat`](../../loadformat/) value if possible.

```csharp
public static LoadFormat SaveFormatToLoadFormat(SaveFormat saveFormat)
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when cannot convert. |

## Examples {#examples}

Shows how to convert a save format to its corresponding load format.

```csharp
Assert.That(FileFormatUtil.SaveFormatToLoadFormat(SaveFormat.Html), Is.EqualTo(LoadFormat.Html));

// Some file types can have documents saved to, but not loaded from using Aspose.Words.
// If we attempt to convert a save format of such a type to a load format, an exception will be thrown.
Assert.Throws<ArgumentException>(() => FileFormatUtil.SaveFormatToLoadFormat(SaveFormat.Jpeg));
```

### See Also {#see-also}

* enum [LoadFormat](../../loadformat/)
* enum [SaveFormat](../../saveformat/)
* class [FileFormatUtil](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
