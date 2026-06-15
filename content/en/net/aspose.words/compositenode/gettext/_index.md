---
title: "GetText"
second_title: "Aspose.Words for .NET"
description: "Discover the CompositeNode GetText method to efficiently retrieve text from nodes and their children, enhancing your data processing capabilities."
type: docs
url: "/net/aspose.words/compositenode/gettext/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/gettext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:52+00:00"
---
## CompositeNode.GetText method {#compositenodegettext-method}

Gets the text of this node and of all its children.

```csharp
public override string GetText()
```

## Remarks {#remarks}

The returned string includes all control and special characters as described in [`ControlChar`](../../controlchar/).

## Examples {#examples}

Shows the difference between calling the GetText and ToString methods on a node.

```csharp
Document doc = new Document();

DocumentBuilder builder = new DocumentBuilder(doc);
builder.InsertField("MERGEFIELD Field");

// GetText will retrieve the visible text as well as field codes and special characters.
Assert.That(doc.GetText().Trim(), Is.EqualTo("\u0013MERGEFIELD Field\u0014«Field»\u0015"));

// ToString will give us the document's appearance if saved to a passed save format.
Assert.That(doc.ToString(SaveFormat.Text).Trim(), Is.EqualTo("«Field»"));
```

Shows how to output all paragraphs in a document that are list items.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.ListFormat.ApplyNumberDefault();
builder.Writeln("Numbered list item 1");
builder.Writeln("Numbered list item 2");
builder.Writeln("Numbered list item 3");
builder.ListFormat.RemoveNumbers();

builder.ListFormat.ApplyBulletDefault();
builder.Writeln("Bulleted list item 1");
builder.Writeln("Bulleted list item 2");
builder.Writeln("Bulleted list item 3");
builder.ListFormat.RemoveNumbers();

NodeCollection paras = doc.GetChildNodes(NodeType.Paragraph, true);

foreach (Paragraph para in paras.OfType<Paragraph>().Where(p => p.ListFormat.IsListItem).ToList())
{ 
    Console.WriteLine($"This paragraph belongs to list ID# {para.ListFormat.List.ListId}, number style \"{para.ListFormat.ListLevel.NumberStyle}\"");
    Console.WriteLine($"\t\"{para.GetText().Trim()}\"");
}
```

### See Also {#see-also}

* class [CompositeNode](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
