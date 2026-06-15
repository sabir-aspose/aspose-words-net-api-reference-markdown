---
title: "Document"
second_title: "Aspose.Words for .NET"
description: "Discover the CssSavingArgs Document property to access the current document being saved, enhancing your workflow efficiency and document management."
type: docs
url: "/net/aspose.words.saving/csssavingargs/document/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/csssavingargs/document/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:37+00:00"
---
## CssSavingArgs.Document property {#csssavingargsdocument-property}

Gets the document object that is currently being saved.

```csharp
public Document Document { get; }
```

## Examples {#examples}

Shows how to work with CSS stylesheets that an HTML conversion creates.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

// Create an "HtmlFixedSaveOptions" object, which we can pass to the document's "Save" method
// to modify how we convert the document to HTML.
HtmlSaveOptions options = new HtmlSaveOptions();

// Set the "CssStylesheetType" property to "CssStyleSheetType.External" to
// accompany a saved HTML document with an external CSS stylesheet file.
options.CssStyleSheetType = CssStyleSheetType.External;

// Below are two ways of specifying directories and filenames for output CSS stylesheets.
// 1 -  Use the "CssStyleSheetFileName" property to assign a filename to our stylesheet:
options.CssStyleSheetFileName = ArtifactsDir + "SavingCallback.ExternalCssFilenames.css";

// 2 -  Use a custom callback to name our stylesheet:
options.CssSavingCallback =
    new CustomCssSavingCallback(ArtifactsDir + "SavingCallback.ExternalCssFilenames.css", true, false);

doc.Save(ArtifactsDir + "SavingCallback.ExternalCssFilenames.html", options);
```

Shows how to work with CSS stylesheets that an HTML conversion creates (CustomCssSavingCallback).

```csharp
/// <summary>
/// Sets a custom filename, along with other parameters for an external CSS stylesheet.
/// </summary>
private class CustomCssSavingCallback : ICssSavingCallback
{
    public CustomCssSavingCallback(string cssDocFilename, bool isExportNeeded, bool keepCssStreamOpen)
    {
        mCssTextFileName = cssDocFilename;
        mIsExportNeeded = isExportNeeded;
        mKeepCssStreamOpen = keepCssStreamOpen;
    }

    public void CssSaving(CssSavingArgs args)
    {
        // We can access the entire source document via the "Document" property.
        Assert.That(args.Document.OriginalFileName.EndsWith("Rendering.docx"), Is.True);

        args.CssStream = new FileStream(mCssTextFileName, FileMode.Create);
        args.IsExportNeeded = mIsExportNeeded;
        args.KeepCssStreamOpen = mKeepCssStreamOpen;

        Assert.That(args.CssStream.CanWrite, Is.True);
    }

    private readonly string mCssTextFileName;
    private readonly bool mIsExportNeeded;
    private readonly bool mKeepCssStreamOpen;
}
```

### See Also {#see-also}

* class [Document](../../../aspose.words/document/)
* class [CssSavingArgs](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
