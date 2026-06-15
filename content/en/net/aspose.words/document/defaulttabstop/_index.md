---
title: "DefaultTabStop"
second_title: "Aspose.Words for .NET"
description: "Discover how to customize the DefaultTabStop property to set precise tab intervals in points, enhancing your document formatting and layout."
type: docs
url: "/net/aspose.words/document/defaulttabstop/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/defaulttabstop/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:18+00:00"
---
## Document.DefaultTabStop property {#documentdefaulttabstop-property}

Gets or sets the interval (in points) between the default tab stops.

```csharp
public double DefaultTabStop { get; set; }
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

* class [TabStopCollection](../../tabstopcollection/)
* class [TabStop](../../tabstop/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
