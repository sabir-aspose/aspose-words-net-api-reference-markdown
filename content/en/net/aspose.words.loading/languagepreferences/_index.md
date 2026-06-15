---
title: "LanguagePreferences"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.LanguagePreferences class to effortlessly customize and manage language settings for enhanced document processing."
type: docs
url: "/net/aspose.words.loading/languagepreferences/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/languagepreferences/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:54+00:00"
---
## LanguagePreferences class {#languagepreferences-class}

Allows to set up language preferences.

To learn more, visit the [Specify Load Options](https://docs.aspose.com/words/net/specify-load-options/) documentation article.

```csharp
public class LanguagePreferences
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [LanguagePreferences](languagepreferences/)() | The default constructor. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [DefaultEditingLanguage](../../aspose.words.loading/languagepreferences/defaulteditinglanguage/) { get; set; } | Gets or sets default editing language. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [AddEditingLanguage](../../aspose.words.loading/languagepreferences/addeditinglanguage/)(*[EditingLanguage](../editinglanguage/)*) | Adds additional editing language. |
| [AddEditingLanguages](../../aspose.words.loading/languagepreferences/addeditinglanguages/)(*EditingLanguage[]*) | Adds additional editing languages. |

## Remarks {#remarks}

Implements ‘Set the Office Language Preferences’ dialog in Word.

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

* namespace [Aspose.Words.Loading](../../aspose.words.loading/)
* assembly [Aspose.Words](../../)
