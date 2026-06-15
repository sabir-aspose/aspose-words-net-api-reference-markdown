---
title: "LocaleId"
second_title: "Aspose.Words for .NET"
description: "Discover how the Font LocaleId property enhances your text formatting by managing locale identifiers for diverse character languages. Improve your coding today!"
type: docs
url: "/net/aspose.words/font/localeid/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/localeid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:10+00:00"
---
## Font.LocaleId property {#fontlocaleid-property}

Gets or sets the locale identifier (language) of the formatted characters.

```csharp
public int LocaleId { get; set; }
```

## Remarks {#remarks}

For the list of locale identifiers see [https://msdn.microsoft.com/en-us/library/cc233965.aspx](https://msdn.microsoft.com/en-us/library/cc233965.aspx)

## Examples {#examples}

Shows how to set the locale of the text that we are adding with a document builder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// If we set the font's locale to English and insert some Russian text,
// the English locale spell checker will not recognize the text and detect it as a spelling error.
builder.Font.LocaleId = new CultureInfo("en-US", false).LCID;
builder.Writeln("Привет!");

// Set a matching locale for the text that we are about to add to apply the appropriate spell checker.
builder.Font.LocaleId = new CultureInfo("ru-RU", false).LCID;
builder.Writeln("Привет!");

doc.Save(ArtifactsDir + "Font.LocaleId.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
