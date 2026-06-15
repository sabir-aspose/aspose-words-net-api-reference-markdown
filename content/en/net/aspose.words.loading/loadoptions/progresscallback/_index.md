---
title: "ProgressCallback"
second_title: "Aspose.Words for .NET"
description: "Discover the LoadOptions ProgressCallback property to track document loading progress efficiently. Enhance your app's performance and user experience!"
type: docs
url: "/net/aspose.words.loading/loadoptions/progresscallback/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/progresscallback/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:08+00:00"
---
## LoadOptions.ProgressCallback property {#loadoptionsprogresscallback-property}

Called during loading a document and accepts data about loading progress.

```csharp
public IDocumentLoadingCallback ProgressCallback { get; set; }
```

## Remarks {#remarks}

Docx, FlatOpc, Docm, Dotm, Dotx, Markdown, Rtf, WordML, Doc, Dot, Odt, Ott formats supported.

## Examples {#examples}

Shows how to notify the user if document loading exceeded expected loading time.

```csharp
LoadingProgressCallback progressCallback = new LoadingProgressCallback();

LoadOptions loadOptions = new LoadOptions { ProgressCallback = progressCallback };

try
{
    Document doc = new Document(MyDir + "Big document.docx", loadOptions);
}
catch (OperationCanceledException exception)
{
    Console.WriteLine(exception.Message);

    // Handle loading duration issue.
}
```

Shows how to notify the user if document loading exceeded expected loading time (LoadingProgressCallback).

```csharp
/// <summary>
/// Cancel a document loading after the "MaxDuration" seconds.
/// </summary>
public class LoadingProgressCallback : IDocumentLoadingCallback
{
    /// <summary>
    /// Ctr.
    /// </summary>
    public LoadingProgressCallback()
    {
        mLoadingStartedAt = DateTime.Now;
    }

    /// <summary>
    /// Callback method which called during document loading.
    /// </summary>
    /// <param name="args">Loading arguments.</param>
    public void Notify(DocumentLoadingArgs args)
    {
        DateTime canceledAt = DateTime.Now;
        double ellapsedSeconds = (canceledAt - mLoadingStartedAt).TotalSeconds;

        if (ellapsedSeconds > MaxDuration)
            throw new OperationCanceledException($"EstimatedProgress = {args.EstimatedProgress}; CanceledAt = {canceledAt}");
    }

    /// <summary>
    /// Date and time when document loading is started.
    /// </summary>
    private readonly DateTime mLoadingStartedAt;

    /// <summary>
    /// Maximum allowed duration in sec.
    /// </summary>
    private const double MaxDuration = 0.5;
}
```

### See Also {#see-also}

* interface [IDocumentLoadingCallback](../../idocumentloadingcallback/)
* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
