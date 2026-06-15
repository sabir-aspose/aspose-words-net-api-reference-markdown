---
title: "SpellingChecked"
second_title: "Aspose.Words for .NET"
description: "Ensure your document is error-free with the SpellingChecked property. Discover if your content has been thoroughly spell-checked for professionalism."
type: docs
url: "/net/aspose.words/document/spellingchecked/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/spellingchecked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:03+00:00"
---
## Document.SpellingChecked property {#documentspellingchecked-property}

Returns `true` if the document has been checked for spelling.

```csharp
public bool SpellingChecked { get; set; }
```

## Remarks {#remarks}

To recheck the spelling in the document, set this property to `false`.

## Examples {#examples}

Shows how to set spelling or grammar verifying.

```csharp
Document doc = new Document();

// The string with spelling errors.
doc.FirstSection.Body.FirstParagraph.Runs.Add(new Run(doc, "The speeling in this documentz is all broked."));

// Spelling/Grammar check start if we set properties to false.
// We can see all errors in Microsoft Word via Review -> Spelling & Grammar.
// Note that Microsoft Word does not start grammar/spell check automatically for DOC and RTF document format.
doc.SpellingChecked = checkSpellingGrammar;
doc.GrammarChecked = checkSpellingGrammar;

doc.Save(ArtifactsDir + "Document.SpellingOrGrammar.docx");
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
