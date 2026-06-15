---
title: "IDocumentLoadingCallback"
second_title: "Aspose.Words for .NET"
description: "Customize document loading with Aspose.Words.IDocumentLoadingCallback. Implement your own method for enhanced control and flexibility in document management."
type: docs
url: "/net/aspose.words.loading/idocumentloadingcallback/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/idocumentloadingcallback/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:51+00:00"
---
## IDocumentLoadingCallback interface {#idocumentloadingcallback-interface}

Implement this interface if you want to have your own custom method called during loading a document.

```csharp
public interface IDocumentLoadingCallback
```

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Notify](../../aspose.words.loading/idocumentloadingcallback/notify/)(*[DocumentLoadingArgs](../documentloadingargs/)*) | This is called to notify of document loading progress. |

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

* namespace [Aspose.Words.Loading](../../aspose.words.loading/)
* assembly [Aspose.Words](../../)
