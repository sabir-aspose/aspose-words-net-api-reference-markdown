---
title: "Field"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldMergingArgsBase Field property to access the current merge field object effortlessly. Enhance your data merging efficiency today!"
type: docs
url: "/net/aspose.words.mailmerging/fieldmergingargsbase/field/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/fieldmergingargsbase/field/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:00+00:00"
---
## FieldMergingArgsBase.Field property {#fieldmergingargsbasefield-property}

Gets the object that represents the current merge field.

```csharp
public FieldMergeField Field { get; }
```

## Examples {#examples}

Shows how to execute a mail merge with a custom callback that handles merge data in the form of HTML documents.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.InsertField(@"MERGEFIELD  html_Title  \b Content");
builder.InsertField(@"MERGEFIELD  html_Body  \b Content");

object[] mergeData =
{
    "<html>" +
        "<h1>" +
            "<span style=\"color: #0000ff; font-family: Arial;\">Hello World!</span>" +
        "</h1>" +
    "</html>", 

    "<html>" +
        "<blockquote>" +
            "<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>" +
        "</blockquote>" +
    "</html>"
};

doc.MailMerge.FieldMergingCallback = new HandleMergeFieldInsertHtml();
doc.MailMerge.Execute(new[] { "html_Title", "html_Body" }, mergeData);

doc.Save(ArtifactsDir + "MailMergeEvent.MergeHtml.docx");
```

Shows how to execute a mail merge with a custom callback that handles merge data in the form of HTML documents (HandleMergeFieldInsertHtml).

```csharp
/// <summary>
/// If the mail merge encounters a MERGEFIELD whose name starts with the "html_" prefix,
/// this callback parses its merge data as HTML content and adds the result to the document location of the MERGEFIELD.
/// </summary>
private class HandleMergeFieldInsertHtml : IFieldMergingCallback
{
    /// <summary>
    /// Called when a mail merge merges data into a MERGEFIELD.
    /// </summary>
    void IFieldMergingCallback.FieldMerging(FieldMergingArgs args)
    {
        if (args.DocumentFieldName.StartsWith("html_") && args.Field.GetFieldCode().Contains("\\b"))
        {
            // Add parsed HTML data to the document's body.
            DocumentBuilder builder = new DocumentBuilder(args.Document);
            builder.MoveToMergeField(args.DocumentFieldName);
            builder.InsertHtml((string)args.FieldValue);

            // Since we have already inserted the merged content manually,
            // we will not need to respond to this event by returning content via the "Text" property. 
            args.Text = string.Empty;
        }
    }

    void IFieldMergingCallback.ImageFieldMerging(ImageFieldMergingArgs args)
    {
        // Do nothing.
    }
}
```

### See Also {#see-also}

* class [FieldMergeField](../../../aspose.words.fields/fieldmergefield/)
* class [FieldMergingArgsBase](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
