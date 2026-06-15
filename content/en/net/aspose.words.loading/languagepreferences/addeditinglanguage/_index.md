---
title: "AddEditingLanguage"
second_title: "Aspose.Words for .NET"
description: "Enhance your editing experience with the LanguagePreferences AddEditingLanguage method. Easily add and manage multiple editing languages for seamless workflow."
type: docs
url: "/net/aspose.words.loading/languagepreferences/addeditinglanguage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/languagepreferences/addeditinglanguage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:54+00:00"
---
## LanguagePreferences.AddEditingLanguage method {#languagepreferencesaddeditinglanguage-method}

Adds additional editing language.

```csharp
public void AddEditingLanguage(EditingLanguage language)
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

* enum [EditingLanguage](../../editinglanguage/)
* class [LanguagePreferences](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
