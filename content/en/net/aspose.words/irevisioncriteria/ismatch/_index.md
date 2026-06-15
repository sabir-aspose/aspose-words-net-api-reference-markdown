---
title: "IsMatch"
second_title: "Aspose.Words for .NET"
description: "Discover how the IRevisionCriteria IsMatch method effectively verifies if a specific revision aligns with your criteria for optimal results."
type: docs
url: "/net/aspose.words/irevisioncriteria/ismatch/"
source_url: "https://reference.aspose.com/words/net/aspose.words/irevisioncriteria/ismatch/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:13+00:00"
---
## IRevisionCriteria.IsMatch method {#irevisioncriteriaismatch-method}

Checks whether or not specified *revision* matches criteria.

```csharp
public bool IsMatch(Revision revision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| revision | Revision | The [`Revision`](../../revision/) instance to match criteria. |

### Return Value {#return-value}

`True` if the *revision* matches criteria, otherwise `False`.

## Remarks {#remarks}

The method implementation should not accept/reject the revision or modify it in any way due to unexpected results.

## Examples {#examples}

Shows how to accept or reject revision based on criteria.

```csharp
public void RevisionSpecifiedCriteria()
{
    Document doc = new Document();
    DocumentBuilder builder = new DocumentBuilder(doc);
    builder.Write("This does not count as a revision. ");

    // To register our edits as revisions, we need to declare an author, and then start tracking them.
    doc.StartTrackRevisions("John Doe", DateTime.Now);
    builder.Write("This is insertion revision #1. ");
    doc.StopTrackRevisions();

    doc.StartTrackRevisions("Jane Doe", DateTime.Now);
    builder.Write("This is insertion revision #2. ");
    // Remove a run "This does not count as a revision.".
    doc.FirstSection.Body.FirstParagraph.Runs[0].Remove();
    doc.StopTrackRevisions();

    Assert.That(doc.Revisions.Count, Is.EqualTo(3));
    // We have two revisions from different authors, so we need to accept only one.
    doc.Revisions.Accept(new RevisionCriteria("John Doe", RevisionType.Insertion));
    Assert.That(doc.Revisions.Count, Is.EqualTo(2));
    // Reject revision with different author name and revision type.
    doc.Revisions.Reject(new RevisionCriteria("Jane Doe", RevisionType.Deletion));
    Assert.That(doc.Revisions.Count, Is.EqualTo(1));

    doc.Save(ArtifactsDir + "Revision.RevisionSpecifiedCriteria.docx");
}

/// <summary>
/// Control when certain revision should be accepted/rejected.
/// </summary>
public class RevisionCriteria : IRevisionCriteria
{
    private readonly string AuthorName;
    private readonly RevisionType RevisionType;

    public RevisionCriteria(string authorName, RevisionType revisionType)
    {
        AuthorName = authorName;
        RevisionType = revisionType;
    }

    public bool IsMatch(Revision revision)
    {
        return revision.Author == AuthorName && revision.RevisionType == RevisionType;
    }
}
```

### See Also {#see-also}

* class [Revision](../../revision/)
* interface [IRevisionCriteria](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
