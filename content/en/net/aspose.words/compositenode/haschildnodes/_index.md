---
title: "HasChildNodes"
second_title: "Aspose.Words for .NET"
description: "Discover if a CompositeNode has child nodes with the HasChildNodes property. Simplify your coding with this essential feature for efficient node management."
type: docs
url: "/net/aspose.words/compositenode/haschildnodes/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/haschildnodes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:53+00:00"
---
## CompositeNode.HasChildNodes property {#compositenodehaschildnodes-property}

Returns `true` if this node has any child nodes.

```csharp
public bool HasChildNodes { get; }
```

## Examples {#examples}

Shows how to combine the rows from two tables into one.

```csharp
Document doc = new Document(MyDir + "Tables.docx");

// Below are two ways of getting a table from a document.
// 1 -  From the "Tables" collection of a Body node:
Table firstTable = doc.FirstSection.Body.Tables[0];

// 2 -  Using the "GetChild" method:
Table secondTable = (Table)doc.GetChild(NodeType.Table, 1, true);

// Append all rows from the current table to the next.
while (secondTable.HasChildNodes)
    firstTable.Rows.Add(secondTable.FirstRow);

// Remove the empty table container.
secondTable.Remove();

doc.Save(ArtifactsDir + "Table.CombineTables.docx");
```

### See Also {#see-also}

* class [CompositeNode](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
