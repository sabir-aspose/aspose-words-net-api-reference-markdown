---
title: "BaseStyleName"
second_title: "Aspose.Words for .NET"
description: "Discover how to customize the BaseStyleName property to enhance your design. Easily get or set the style name for improved visual appeal!"
type: docs
url: "/net/aspose.words/style/basestylename/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/basestylename/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:48+00:00"
---
## Style.BaseStyleName property {#stylebasestylename-property}

Gets/sets the name of the style this style is based on.

```csharp
public string BaseStyleName { get; set; }
```

## Remarks {#remarks}

This will be an empty string if the style is not based on any other style and it can be set to an empty string.

## Examples {#examples}

Shows how to use style aliases.

```csharp
Document doc = new Document(MyDir + "Style with alias.docx");

// This document contains a style named "MyStyle,MyStyle Alias 1,MyStyle Alias 2".
// If a style's name has multiple values separated by commas, each clause is a separate alias.
Style style = doc.Styles["MyStyle"];
Assert.That(style.Aliases, Is.EqualTo(new [] { "MyStyle Alias 1", "MyStyle Alias 2" }));
Assert.That(style.BaseStyleName, Is.EqualTo("Title"));
Assert.That(style.LinkedStyleName, Is.EqualTo("MyStyle Char"));

// We can reference a style using its alias, as well as its name.
Assert.That(doc.Styles["MyStyle Alias 2"], Is.EqualTo(doc.Styles["MyStyle Alias 1"]));

DocumentBuilder builder = new DocumentBuilder(doc);
builder.MoveToDocumentEnd();
builder.ParagraphFormat.Style = doc.Styles["MyStyle Alias 1"];
builder.Writeln("Hello world!");
builder.ParagraphFormat.Style = doc.Styles["MyStyle Alias 2"];
builder.Write("Hello again!");

Assert.That(doc.FirstSection.Body.Paragraphs[1].ParagraphFormat.Style, Is.EqualTo(doc.FirstSection.Body.Paragraphs[0].ParagraphFormat.Style));
```

### See Also {#see-also}

* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
