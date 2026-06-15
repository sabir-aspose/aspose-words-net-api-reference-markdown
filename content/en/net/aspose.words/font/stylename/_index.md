---
title: "StyleName"
second_title: "Aspose.Words for .NET"
description: "Discover the Font StyleName property, easily manage character styles for enhanced text formatting and design flexibility in your projects."
type: docs
url: "/net/aspose.words/font/stylename/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/stylename/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:30+00:00"
---
## Font.StyleName property {#fontstylename-property}

Gets or sets the name of the character style applied to this formatting.

```csharp
public string StyleName { get; set; }
```

## Examples {#examples}

Shows how to change the style of existing text.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Below are two ways of referencing styles.
// 1 -  Using the style name:
builder.Font.StyleName = "Emphasis";
builder.Writeln("Text originally in \"Emphasis\" style");

// 2 -  Using a built-in style identifier:
builder.Font.StyleIdentifier = StyleIdentifier.IntenseEmphasis;
builder.Writeln("Text originally in \"Intense Emphasis\" style");

// Convert all uses of one style to another,
// using the above methods to reference old and new styles.
foreach (Run run in doc.GetChildNodes(NodeType.Run, true))
{
    if (run.Font.StyleName == "Emphasis")
        run.Font.StyleName = "Strong";

    if (run.Font.StyleIdentifier == StyleIdentifier.IntenseEmphasis)
        run.Font.StyleIdentifier = StyleIdentifier.Strong;
}

doc.Save(ArtifactsDir + "Font.ChangeStyle.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
