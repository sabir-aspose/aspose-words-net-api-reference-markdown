---
title: "DisplayBackgroundShape"
second_title: "Aspose.Words for .NET"
description: "Discover the DisplayBackgroundShape property in ViewOptions to enhance your print layout with customizable background shapes for a polished look."
type: docs
url: "/net/aspose.words.settings/viewoptions/displaybackgroundshape/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/viewoptions/displaybackgroundshape/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:33+00:00"
---
## ViewOptions.DisplayBackgroundShape property {#viewoptionsdisplaybackgroundshape-property}

Controls display of the background shape in print layout view.

```csharp
public bool DisplayBackgroundShape { get; set; }
```

## Examples {#examples}

Shows how to hide/display document background images in view options.

```csharp
// Use an HTML string to create a new document with a flat background color.
const string html = 
@"<html>
    <body style='background-color: blue'>
        <p>Hello world!</p>
    </body>
</html>";

Document doc = new Document(new MemoryStream(Encoding.Unicode.GetBytes(html)));

// The source for the document has a flat color background,
// the presence of which will set the "DisplayBackgroundShape" flag to "true".
Assert.That(doc.ViewOptions.DisplayBackgroundShape, Is.True);

// Keep the "DisplayBackgroundShape" as "true" to get the document to display the background color.
// This may affect some text colors to improve visibility.
// Set the "DisplayBackgroundShape" to "false" to not display the background color.
doc.ViewOptions.DisplayBackgroundShape = displayBackgroundShape;

doc.Save(ArtifactsDir + "ViewOptions.DisplayBackgroundShape.docx");
```

### See Also {#see-also}

* class [ViewOptions](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
