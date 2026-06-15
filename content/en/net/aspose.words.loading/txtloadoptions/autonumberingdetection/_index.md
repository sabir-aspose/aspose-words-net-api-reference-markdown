---
title: "AutoNumberingDetection"
second_title: "Aspose.Words for .NET"
description: "Discover TxtLoadOptions' AutoNumberingDetection property. Easily enable or disable automatic numbering for seamless document loading. Default is true."
type: docs
url: "/net/aspose.words.loading/txtloadoptions/autonumberingdetection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/txtloadoptions/autonumberingdetection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:30+00:00"
---
## TxtLoadOptions.AutoNumberingDetection property {#txtloadoptionsautonumberingdetection-property}

Gets or sets a boolean value indicating either automatic numbering detection will be performed while loading a document. The default value is `true`.

```csharp
public bool AutoNumberingDetection { get; set; }
```

## Examples {#examples}

Shows how to disable automatic numbering detection.

```csharp
TxtLoadOptions options = new TxtLoadOptions { AutoNumberingDetection = false };
Document doc = new Document(MyDir + "Number detection.txt", options);
```

### See Also {#see-also}

* class [TxtLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
