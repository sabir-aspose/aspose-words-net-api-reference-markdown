---
title: "DefaultFont"
second_title: "Aspose.Words for .NET"
description: "Discover the StyleCollection DefaultFont property for seamless document text formatting. Enhance your documents with consistent, professional style."
type: docs
url: "/net/aspose.words/stylecollection/defaultfont/"
source_url: "https://reference.aspose.com/words/net/aspose.words/stylecollection/defaultfont/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:11+00:00"
---
## StyleCollection.DefaultFont property {#stylecollectiondefaultfont-property}

Gets document default text formatting.

```csharp
public Font DefaultFont { get; }
```

## Remarks {#remarks}

Note that document-wide defaults were introduced in Microsoft Word 2007 and are fully supported in OOXML formats (Docx) only. Earlier document formats have limited support for this feature and only font names can be stored.

## Examples {#examples}

Shows how to add a Style to a document’s styles collection.

```csharp
Document doc = new Document();

StyleCollection styles = doc.Styles;
// Set default parameters for new styles that we may later add to this collection.
styles.DefaultFont.Name = "Courier New";
// If we add a style of the "StyleType.Paragraph", the collection will apply the values of
// its "DefaultParagraphFormat" property to the style's "ParagraphFormat" property.
styles.DefaultParagraphFormat.FirstLineIndent = 15.0;
// Add a style, and then verify that it has the default settings.
styles.Add(StyleType.Paragraph, "MyStyle");

Assert.That(styles[4].Font.Name, Is.EqualTo("Courier New"));
Assert.That(styles["MyStyle"].ParagraphFormat.FirstLineIndent, Is.EqualTo(15.0));
```

### See Also {#see-also}

* class [Font](../../font/)
* class [StyleCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
