---
title: "DefaultFontSubstitution"
second_title: "Aspose.Words for .NET"
description: "Discover how the DefaultFontSubstitution property optimizes font settings for seamless typography. Enhance your design with effective font substitution rules."
type: docs
url: "/net/aspose.words.fonts/fontsubstitutionsettings/defaultfontsubstitution/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontsubstitutionsettings/defaultfontsubstitution/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:20+00:00"
---
## FontSubstitutionSettings.DefaultFontSubstitution property {#fontsubstitutionsettingsdefaultfontsubstitution-property}

Settings related to default font substitution rule.

```csharp
public DefaultFontSubstitutionRule DefaultFontSubstitution { get; }
```

## Examples {#examples}

Shows how to set the default font substitution rule.

```csharp
Document doc = new Document();
FontSettings fontSettings = new FontSettings();
doc.FontSettings = fontSettings;

// Get the default substitution rule within FontSettings.
// This rule will substitute all missing fonts with "Times New Roman".
DefaultFontSubstitutionRule defaultFontSubstitutionRule =
    fontSettings.SubstitutionSettings.DefaultFontSubstitution;
Assert.That(defaultFontSubstitutionRule.Enabled, Is.True);
Assert.That(defaultFontSubstitutionRule.DefaultFontName, Is.EqualTo("Times New Roman"));

// Set the default font substitute to "Courier New".
defaultFontSubstitutionRule.DefaultFontName = "Courier New";

// Using a document builder, add some text in a font that we do not have to see the substitution take place,
// and then render the result in a PDF.
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Name = "Missing Font";
builder.Writeln("Line written in a missing font, which will be substituted with Courier New.");

doc.Save(ArtifactsDir + "FontSettings.DefaultFontSubstitutionRule.pdf");
```

### See Also {#see-also}

* class [DefaultFontSubstitutionRule](../../defaultfontsubstitutionrule/)
* class [FontSubstitutionSettings](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
