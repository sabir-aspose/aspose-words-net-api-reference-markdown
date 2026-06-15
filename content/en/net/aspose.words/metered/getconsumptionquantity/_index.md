---
title: "GetConsumptionQuantity"
second_title: "Aspose.Words for .NET"
description: "Discover the Metered GetConsumptionQuantity method to efficiently retrieve file size data and optimize your resource management. Enhance your data insights!"
type: docs
url: "/net/aspose.words/metered/getconsumptionquantity/"
source_url: "https://reference.aspose.com/words/net/aspose.words/metered/getconsumptionquantity/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:28+00:00"
---
## Metered.GetConsumptionQuantity method {#meteredgetconsumptionquantity-method}

Gets consumption file size

```csharp
public static decimal GetConsumptionQuantity()
```

### Return Value {#return-value}

consumption quantity

## Examples {#examples}

Shows how to activate a Metered license and track credit/consumption.

```csharp
// Create a new Metered license, and then print its usage statistics.
Metered metered = new Metered();
metered.SetMeteredKey("MyPublicKey", "MyPrivateKey");

Console.WriteLine($"Is metered license accepted: {Metered.IsMeteredLicensed()}");
Console.WriteLine($"Product name: {metered.GetProductName()}");
Console.WriteLine($"Credit before operation: {Metered.GetConsumptionCredit()}");
Console.WriteLine($"Consumption quantity before operation: {Metered.GetConsumptionQuantity()}");

// Operate using Aspose.Words, and then print our metered stats again to see how much we spent.
Document doc = new Document(MyDir + "Document.docx");
doc.Save(ArtifactsDir + "Metered.Usage.pdf");

// Aspose Metered Licensing mechanism does not send the usage data to purchase server every time,
// you need to use waiting.
System.Threading.Thread.Sleep(10000);

Console.WriteLine($"Credit after operation: {Metered.GetConsumptionCredit()}");
Console.WriteLine($"Consumption quantity after operation: {Metered.GetConsumptionQuantity()}");
```

### See Also {#see-also}

* class [Metered](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
