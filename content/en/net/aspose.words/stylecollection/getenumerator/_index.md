---
title: "GetEnumerator"
second_title: "Aspose.Words for .NET"
description: "Discover the StyleCollection GetEnumerator method to effortlessly list styles alphabetically by name. Enhance your coding efficiency today!"
type: docs
url: "/net/aspose.words/stylecollection/getenumerator/"
source_url: "https://reference.aspose.com/words/net/aspose.words/stylecollection/getenumerator/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:14+00:00"
---
## StyleCollection.GetEnumerator method {#stylecollectiongetenumerator-method}

Gets an enumerator object that will enumerate styles in the alphabetical order of their names.

```csharp
public IEnumerator<Style> GetEnumerator()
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

* class [Style](../../style/)
* class [StyleCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
