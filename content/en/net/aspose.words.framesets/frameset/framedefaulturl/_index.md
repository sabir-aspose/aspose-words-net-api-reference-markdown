---
title: "FrameDefaultUrl"
second_title: "Aspose.Words for .NET"
description: "Discover the Frameset FrameDefaultUrl property to easily set web page URLs or document files for seamless frame displays. Enhance your web experience!"
type: docs
url: "/net/aspose.words.framesets/frameset/framedefaulturl/"
source_url: "https://reference.aspose.com/words/net/aspose.words.framesets/frameset/framedefaulturl/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:46+00:00"
---
## Frameset.FrameDefaultUrl property {#framesetframedefaulturl-property}

Gets or sets the web page URL or document file name to display in this frame.

```csharp
public string FrameDefaultUrl { get; set; }
```

## Examples {#examples}

Shows how to access frames on-page.

```csharp
// Document contains several frames with links to other documents.
Document doc = new Document(MyDir + "Frameset.docx");

Assert.That(doc.Frameset.ChildFramesets.Count, Is.EqualTo(3));
// We can check the default URL (a web page URL or local document) or if the frame is an external resource.
Assert.That(doc.Frameset.ChildFramesets[0].ChildFramesets[0].FrameDefaultUrl, Is.EqualTo("https://file-examples-com.github.io/uploads/2017/02/file-sample_100kB.docx"));
Assert.That(doc.Frameset.ChildFramesets[0].ChildFramesets[0].IsFrameLinkToFile, Is.True);

Assert.That(doc.Frameset.ChildFramesets[1].FrameDefaultUrl, Is.EqualTo("Document.docx"));
Assert.That(doc.Frameset.ChildFramesets[1].IsFrameLinkToFile, Is.False);

// Change properties for one of our frames.
doc.Frameset.ChildFramesets[0].ChildFramesets[0].FrameDefaultUrl =
    "https://github.com/aspose-words/Aspose.Words-for-.NET/blob/master/Examples/Data/Absolute%20position%20tab.docx";
doc.Frameset.ChildFramesets[0].ChildFramesets[0].IsFrameLinkToFile = false;
```

### See Also {#see-also}

* class [Frameset](../)
* namespace [Aspose.Words.Framesets](../../../aspose.words.framesets/)
* assembly [Aspose.Words](../../../)
