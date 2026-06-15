---
title: "Count"
second_title: "Aspose.Words for .NET"
description: "Discover the BaseWebExtensionCollection Count property to easily retrieve the total number of elements, enhancing your web development efficiency."
type: docs
url: "/net/aspose.words.webextensions/basewebextensioncollection-1/count/"
source_url: "https://reference.aspose.com/words/net/aspose.words.webextensions/basewebextensioncollection-1/count/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:34+00:00"
---
## BaseWebExtensionCollection<T>.Count property {#basewebextensioncollectionlttgtcount-property}

Gets the number of elements contained in the collection.

```csharp
public int Count { get; }
```

## Examples {#examples}

Shows how to work with a document’s collection of web extensions.

```csharp
Document doc = new Document(MyDir + "Web extension.docx");

Assert.That(doc.WebExtensionTaskPanes.Count, Is.EqualTo(1));

// Print all properties of the document's web extension.
WebExtensionPropertyCollection webExtensionPropertyCollection = doc.WebExtensionTaskPanes[0].WebExtension.Properties;
using (IEnumerator<WebExtensionProperty> enumerator = webExtensionPropertyCollection.GetEnumerator())
{
    while (enumerator.MoveNext())
    {
        WebExtensionProperty webExtensionProperty = enumerator.Current;
        Console.WriteLine($"Binding name: {webExtensionProperty.Name}; Binding value: {webExtensionProperty.Value}");
    }
}

// Remove the web extension.
doc.WebExtensionTaskPanes.Remove(0);

Assert.That(doc.WebExtensionTaskPanes.Count, Is.EqualTo(0));
```

### See Also {#see-also}

* class [BaseWebExtensionCollection<T>](../)
* namespace [Aspose.Words.WebExtensions](../../../aspose.words.webextensions/)
* assembly [Aspose.Words](../../../)
