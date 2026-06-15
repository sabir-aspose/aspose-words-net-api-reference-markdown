---
title: "Clear"
second_title: "Aspose.Words for .NET"
description: "Effortlessly clear contents of your structured document tag with the Clear method, and show a defined placeholder for enhanced document management."
type: docs
url: "/net/aspose.words.markup/structureddocumenttag/clear/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttag/clear/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:27+00:00"
---
## StructuredDocumentTag.Clear method {#structureddocumenttagclear-method}

Clears contents of this structured document tag and displays a placeholder if it is defined.

```csharp
public void Clear()
```

## Remarks {#remarks}

It is not possible to clear contents of a structured document tag if it has revisions.

If this structured document tag is mapped to custom XML (with using the [`XmlMapping`](../xmlmapping/) property), the referenced XML node is cleared.

## Examples {#examples}

Shows how to delete contents of structured document tag elements.

```csharp
Document doc = new Document();

// Create a plain text structured document tag, and then append it to the document.
StructuredDocumentTag tag = new StructuredDocumentTag(doc, SdtType.PlainText, MarkupLevel.Block);
doc.FirstSection.Body.AppendChild(tag);

// This structured document tag, which is in the form of a text box, already displays placeholder text.
Assert.That(tag.GetText().Trim(), Is.EqualTo("Click here to enter text."));
Assert.That(tag.IsShowingPlaceholderText, Is.True);

// Create a building block with text contents.
GlossaryDocument glossaryDoc = doc.GlossaryDocument;
BuildingBlock substituteBlock = new BuildingBlock(glossaryDoc);
substituteBlock.Name = "My placeholder";
substituteBlock.AppendChild(new Section(glossaryDoc));
substituteBlock.FirstSection.EnsureMinimum();
substituteBlock.FirstSection.Body.FirstParagraph.AppendChild(new Run(glossaryDoc, "Custom placeholder text."));
glossaryDoc.AppendChild(substituteBlock);

// Set the structured document tag's "PlaceholderName" property to our building block's name to get
// the structured document tag to display the contents of the building block in place of the original default text.
tag.PlaceholderName = "My placeholder";

Assert.That(tag.GetText().Trim(), Is.EqualTo("Custom placeholder text."));
Assert.That(tag.IsShowingPlaceholderText, Is.True);

// Edit the text of the structured document tag and hide the placeholder text.
Run run = (Run)tag.GetChild(NodeType.Run, 0, true);
run.Text = "New text.";
tag.IsShowingPlaceholderText = false;

Assert.That(tag.GetText().Trim(), Is.EqualTo("New text."));

// Use the "Clear" method to clear this structured document tag's contents and display the placeholder again.
tag.Clear();

Assert.That(tag.IsShowingPlaceholderText, Is.True);
Assert.That(tag.GetText().Trim(), Is.EqualTo("Custom placeholder text."));
```

### See Also {#see-also}

* class [StructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
