---
title: "DocumentSavingArgs"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Saving.DocumentSavingArgs class, essential for handling document saving events efficiently in your applications."
type: docs
url: "/net/aspose.words.saving/documentsavingargs/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/documentsavingargs/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:57+00:00"
---
## DocumentSavingArgs class {#documentsavingargs-class}

An argument passed into [`Notify`](../idocumentsavingcallback/notify/).

To learn more, visit the [Save a Document](https://docs.aspose.com/words/net/save-a-document/) documentation article.

```csharp
public sealed class DocumentSavingArgs
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [EstimatedProgress](../../aspose.words.saving/documentsavingargs/estimatedprogress/) { get; } | Overall estimated percentage progress. |

## Examples {#examples}

Shows how to manage a document while saving to html.

```csharp
Document doc = new Document(MyDir + "Big document.docx");

// Following formats are supported: Html, Mhtml, Epub.
HtmlSaveOptions saveOptions = new HtmlSaveOptions(saveFormat)
{
    ProgressCallback = new SavingProgressCallback()
};

var exception = Assert.Throws<OperationCanceledException>(() =>
    doc.Save(ArtifactsDir + $"HtmlSaveOptions.ProgressCallback.{ext}", saveOptions));
Assert.That(exception?.Message.Contains("EstimatedProgress"), Is.True);
```

Shows how to manage a document while saving to html (SavingProgressCallback).

```csharp
/// <summary>
/// Saving progress callback. Cancel a document saving after the "MaxDuration" seconds.
/// </summary>
public class SavingProgressCallback : IDocumentSavingCallback
{
    /// <summary>
    /// Ctr.
    /// </summary>
    public SavingProgressCallback()
    {
        mSavingStartedAt = DateTime.Now;
    }

    /// <summary>
    /// Callback method which called during document saving.
    /// </summary>
    /// <param name="args">Saving arguments.</param>
    public void Notify(DocumentSavingArgs args)
    {
        DateTime canceledAt = DateTime.Now;
        double ellapsedSeconds = (canceledAt - mSavingStartedAt).TotalSeconds;
        if (ellapsedSeconds > MaxDuration)
            throw new OperationCanceledException($"EstimatedProgress = {args.EstimatedProgress}; CanceledAt = {canceledAt}");
    }

    /// <summary>
    /// Date and time when document saving is started.
    /// </summary>
    private readonly DateTime mSavingStartedAt;

    /// <summary>
    /// Maximum allowed duration in sec.
    /// </summary>
    private const double MaxDuration = 0.1d;
}
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
