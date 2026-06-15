---
title: "FileCorruptedException"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.FileCorruptedException class, designed to handle corrupted documents effortlessly during loading. Ensure seamless document management!"
type: docs
url: "/net/aspose.words/filecorruptedexception/"
source_url: "https://reference.aspose.com/words/net/aspose.words/filecorruptedexception/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:39+00:00"
---
## FileCorruptedException class {#filecorruptedexception-class}

Thrown during document load, when the document appears to be corrupted and impossible to load.

To learn more, visit the [Programming with Documents](https://docs.aspose.com/words/net/programming-with-documents/) documentation article.

```csharp
public class FileCorruptedException : Exception
```

## Examples {#examples}

Shows how to catch a FileCorruptedException.

```csharp
try
{
    // If we get an "Unreadable content" error message when trying to open a document using Microsoft Word,
    // chances are that we will get an exception thrown when trying to load that document using Aspose.Words.
    Document doc = new Document(MyDir + "Corrupted document.docx");
}
catch (FileCorruptedException e)
{
    Console.WriteLine(e.Message);
}
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
