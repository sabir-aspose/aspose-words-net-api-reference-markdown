---
title: "BuiltIn"
second_title: "Aspose.Words for .NET"
description: "Discover if a style is a built-in option in MS Word. Enhance your document design with our comprehensive guide to Word's built-in styles!"
type: docs
url: "/net/aspose.words/style/builtin/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/builtin/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:49+00:00"
---
## Style.BuiltIn property {#stylebuiltin-property}

True if this style is one of the built-in styles in MS Word.

```csharp
public bool BuiltIn { get; }
```

## Examples {#examples}

Shows how to differentiate custom styles from built-in styles.

```csharp
Document doc = new Document();

// When we create a document using Microsoft Word, or programmatically using Aspose.Words,
// the document will come with a collection of styles to apply to its text to modify its appearance.
// We can access these built-in styles via the document's "Styles" collection.
// These styles will all have the "BuiltIn" flag set to "true".
Style style = doc.Styles["Emphasis"];

Assert.That(style.BuiltIn, Is.True);

// Create a custom style and add it to the collection.
// Custom styles such as this will have the "BuiltIn" flag set to "false".
style = doc.Styles.Add(StyleType.Character, "MyStyle");
style.Font.Color = Color.Navy;
style.Font.Name = "Courier New";

Assert.That(style.BuiltIn, Is.False);
```

### See Also {#see-also}

* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
