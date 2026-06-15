---
title: "AutomaticallyUpdate"
second_title: "Aspose.Words for .NET"
description: "Discover how the AutomaticallyUpdate property enhances your styles by automatically redefining them for optimal value and performance in your projects."
type: docs
url: "/net/aspose.words/style/automaticallyupdate/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/automaticallyupdate/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:48+00:00"
---
## Style.AutomaticallyUpdate property {#styleautomaticallyupdate-property}

Specifies whether this style is automatically redefined based on the appropriate value.

```csharp
public bool AutomaticallyUpdate { get; set; }
```

## Remarks {#remarks}

If the property value is set to true, MS Word automatically redefines the current style when the appropriate paragraph formatting has been changed.

AutomaticallyUpdate property is applicable to paragraph styles only.

The default value is `false`.

## Examples {#examples}

Shows how to create and apply a custom style.

```csharp
Document doc = new Document();

Style style = doc.Styles.Add(StyleType.Paragraph, "MyStyle");
style.Font.Name = "Times New Roman";
style.Font.Size = 16;
style.Font.Color = Color.Navy;
// Automatically redefine style.
style.AutomaticallyUpdate = true;

DocumentBuilder builder = new DocumentBuilder(doc);

// Apply one of the styles from the document to the paragraph that the document builder is creating.
builder.ParagraphFormat.Style = doc.Styles["MyStyle"];
builder.Writeln("Hello world!");

Style firstParagraphStyle = doc.FirstSection.Body.FirstParagraph.ParagraphFormat.Style;

Assert.That(firstParagraphStyle, Is.EqualTo(style));

// Remove our custom style from the document's styles collection.
doc.Styles["MyStyle"].Remove();

firstParagraphStyle = doc.FirstSection.Body.FirstParagraph.ParagraphFormat.Style;

// Any text that used a removed style reverts to the default formatting.
Assert.That(doc.Styles.Any(s => s.Name == "MyStyle"), Is.False);
Assert.That(firstParagraphStyle.Font.Name, Is.EqualTo("Times New Roman"));
Assert.That(firstParagraphStyle.Font.Size, Is.EqualTo(12.0d));
Assert.That(firstParagraphStyle.Font.Color.ToArgb(), Is.EqualTo(Color.Empty.ToArgb()));
```

### See Also {#see-also}

* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
