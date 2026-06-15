---
title: "Tab"
second_title: "Aspose.Words for .NET"
description: "Discover the ControlChar Tab field, understand the Tab character x0009 for efficient text formatting and enhanced data management."
type: docs
url: "/net/aspose.words/controlchar/tab/"
source_url: "https://reference.aspose.com/words/net/aspose.words/controlchar/tab/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:03:54+00:00"
---
## ControlChar.Tab field {#controlchartab-field}

Tab character: “\x0009” or “\t”.

```csharp
public static readonly string Tab;
```

## Examples {#examples}

Shows how to set a custom interval for tab stop positions.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Set tab stops to appear every 72 points (1 inch).
builder.Document.DefaultTabStop = 72;

// Each tab character snaps the text after it to the next closest tab stop position.
builder.Writeln("Hello" + ControlChar.Tab + "World!");
builder.Writeln("Hello" + ControlChar.TabChar + "World!");
```

### See Also {#see-also}

* class [ControlChar](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
