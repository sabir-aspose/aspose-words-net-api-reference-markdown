---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the Style Type property to effortlessly access and customize paragraph or character styles, enhancing your document's visual appeal."
type: docs
url: "/net/aspose.words/style/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:06+00:00"
---
## Style.Type property {#styletype-property}

Gets the style type (paragraph or character).

```csharp
public StyleType Type { get; }
```

## Examples {#examples}

Shows how to access a document’s style collection.

```csharp
Document doc = new Document();

Assert.That(doc.Styles.Count, Is.EqualTo(4));

// Enumerate and list all the styles that a document created using Aspose.Words contains by default.
using (IEnumerator<Style> stylesEnum = doc.Styles.GetEnumerator())
{
    while (stylesEnum.MoveNext())
    {
        Style curStyle = stylesEnum.Current;
        Console.WriteLine($"Style name:\t\"{curStyle.Name}\", of type \"{curStyle.Type}\"");
        Console.WriteLine($"\tSubsequent style:\t{curStyle.NextParagraphStyleName}");
        Console.WriteLine($"\tIs heading:\t\t\t{curStyle.IsHeading}");
        Console.WriteLine($"\tIs QuickStyle:\t\t{curStyle.IsQuickStyle}");

        Assert.That(curStyle.Document, Is.EqualTo(doc));
    }
}
```

### See Also {#see-also}

* enum [StyleType](../../styletype/)
* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
