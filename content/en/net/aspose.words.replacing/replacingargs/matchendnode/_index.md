---
title: "MatchEndNode"
second_title: "Aspose.Words for .NET"
description: "ReplacingArgs MatchEndNode property guide. Access the ending node of text matches during document search and replace operations."
type: docs
url: "/net/aspose.words.replacing/replacingargs/matchendnode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/replacingargs/matchendnode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:51+00:00"
---
## ReplacingArgs.MatchEndNode property {#replacingargsmatchendnode-property}

Gets the node that contains the end of the match.

```csharp
public Node MatchEndNode { get; }
```

## Examples {#examples}

Shows how to get match end node.

```csharp
[Test]
public void MatchEndNode()
{
    Document doc = new Document();
    DocumentBuilder builder = new DocumentBuilder(doc);

    builder.Writeln("1");
    builder.Writeln("2");
    builder.Writeln("3");

    ReplacingCallback replacingCallback = new ReplacingCallback();
    FindReplaceOptions options = new FindReplaceOptions();
    options.ReplacingCallback = replacingCallback;

    doc.Range.Replace(new Regex("1[\\s\\S]*3"), "X", options);
    Assert.That(replacingCallback.StartNodeText, Is.EqualTo("1"));
    Assert.That(replacingCallback.EndNodeText, Is.EqualTo("3"));
}

/// <summary>
/// The replacing callback.
/// </summary>
private class ReplacingCallback : IReplacingCallback
{
    ReplaceAction IReplacingCallback.Replacing(ReplacingArgs e)
    {
        StartNodeText = e.MatchNode.GetText().Trim();
        EndNodeText = e.MatchEndNode.GetText().Trim();

        return ReplaceAction.Replace;
    }

    internal string StartNodeText { get; private set; }
    internal string EndNodeText { get; private set; }
}
```

### See Also {#see-also}

* class [Node](../../../aspose.words/node/)
* class [ReplacingArgs](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
