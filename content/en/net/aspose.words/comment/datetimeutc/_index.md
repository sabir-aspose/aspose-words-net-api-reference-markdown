---
title: "DateTimeUtc"
second_title: "Aspose.Words for .NET"
description: "Discover the Comment DateTimeUtc property, which retrieves the exact UTC date and time of your comments for accurate tracking and management."
type: docs
url: "/net/aspose.words/comment/datetimeutc/"
source_url: "https://reference.aspose.com/words/net/aspose.words/comment/datetimeutc/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:23+00:00"
---
## Comment.DateTimeUtc property {#commentdatetimeutc-property}

Gets the UTC date and time that the comment was made.

```csharp
public DateTime DateTimeUtc { get; }
```

## Remarks {#remarks}

The default value is MinValue

## Examples {#examples}

Shows how to get UTC date and time.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

DateTime dateTime = DateTime.Now;
Comment comment = new Comment(doc, "John Doe", "J.D.", dateTime);
comment.SetText("My comment.");

builder.CurrentParagraph.AppendChild(comment);

doc.Save(ArtifactsDir + "Comment.UtcDateTime.docx");
doc = new Document(ArtifactsDir + "Comment.UtcDateTime.docx");

comment = (Comment)doc.GetChild(NodeType.Comment, 0, true);
// DateTimeUtc return data without milliseconds.
Assert.That(comment.DateTimeUtc.ToString("yyyy-MM-dd hh:mm:ss"), Is.EqualTo(dateTime.ToUniversalTime().ToString("yyyy-MM-dd hh:mm:ss")));
```

### See Also {#see-also}

* class [Comment](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
