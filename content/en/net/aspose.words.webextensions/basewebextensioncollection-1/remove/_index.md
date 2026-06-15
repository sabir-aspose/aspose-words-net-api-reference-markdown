---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove items from your BaseWebExtensionCollection with our intuitive Remove method. Streamline your data management today!"
type: docs
url: "/net/aspose.words.webextensions/basewebextensioncollection-1/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words.webextensions/basewebextensioncollection-1/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:36+00:00"
---
## BaseWebExtensionCollection<T>.Remove method {#basewebextensioncollectionlttgtremove-method}

Removes the item at the specified index from the collection.

```csharp
public void Remove(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | Int32 | The zero-based index of the collection item. |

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
