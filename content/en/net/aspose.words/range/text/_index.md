---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Discover the Range Text property to easily retrieve and manipulate text within a specified range for enhanced content management."
type: docs
url: "/net/aspose.words/range/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words/range/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:24+00:00"
---
## Range.Text property {#rangetext-property}

Gets the text of the range.

```csharp
public string Text { get; }
```

## Remarks {#remarks}

The returned string includes all control and special characters as described in [`ControlChar`](../../controlchar/).

## Examples {#examples}

Shows how to get the text contents of all the nodes that a range covers.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Hello world!");

Assert.That(doc.Range.Text.Trim(), Is.EqualTo("Hello world!"));
```

### See Also {#see-also}

* class [Range](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
