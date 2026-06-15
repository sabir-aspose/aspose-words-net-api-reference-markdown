---
title: "LanguagePreferences"
second_title: "Aspose.Words for .NET"
description: "Discover LoadOptions LanguagePreferences to customize document loading with preferred languages, enhancing user experience and accessibility."
type: docs
url: "/net/aspose.words.loading/loadoptions/languagepreferences/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/languagepreferences/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:03+00:00"
---
## LoadOptions.LanguagePreferences property {#loadoptionslanguagepreferences-property}

Gets language preferences that will be used when document is loading.

```csharp
public LanguagePreferences LanguagePreferences { get; }
```

## Examples {#examples}

Shows how to apply language preferences when loading a document.

```csharp
LoadOptions loadOptions = new LoadOptions();
loadOptions.LanguagePreferences.AddEditingLanguage(EditingLanguage.Japanese);

Document doc = new Document(MyDir + "No default editing language.docx", loadOptions);

int localeIdFarEast = doc.Styles.DefaultFont.LocaleIdFarEast;
Console.WriteLine(localeIdFarEast == (int)EditingLanguage.Japanese
    ? "The document either has no any FarEast language set in defaults or it was set to Japanese originally."
    : "The document default FarEast language was set to another than Japanese language originally, so it is not overridden.");
```

### See Also {#see-also}

* class [LanguagePreferences](../../languagepreferences/)
* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
