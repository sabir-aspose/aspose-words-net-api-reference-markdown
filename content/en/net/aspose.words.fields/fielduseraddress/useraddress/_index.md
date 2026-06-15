---
title: "UserAddress"
second_title: "Aspose.Words for .NET"
description: "Manage user postal addresses effortlessly with the FieldUserAddress property. Easily retrieve and update current user information for enhanced experience."
type: docs
url: "/net/aspose.words.fields/fielduseraddress/useraddress/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fielduseraddress/useraddress/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:06+00:00"
---
## FieldUserAddress.UserAddress property {#fielduseraddressuseraddress-property}

Gets or sets the current user’s postal address.

```csharp
public string UserAddress { get; set; }
```

## Examples {#examples}

Shows how to use the USERADDRESS field.

```csharp
Document doc = new Document();

// Create a UserInformation object and set it as the source of user information for any fields that we create.
UserInformation userInformation = new UserInformation();
userInformation.Address = "123 Main Street";
doc.FieldOptions.CurrentUser = userInformation;

// Create a USERADDRESS field to display the current user's address,
// taken from the UserInformation object we created above.
DocumentBuilder builder = new DocumentBuilder(doc);
FieldUserAddress fieldUserAddress = (FieldUserAddress)builder.InsertField(FieldType.FieldUserAddress, true);
Assert.That(fieldUserAddress.GetFieldCode(), Is.EqualTo(" USERADDRESS "));
Assert.That(fieldUserAddress.Result, Is.EqualTo("123 Main Street"));

// We can set this property to get our field to override the value currently stored in the UserInformation object.
fieldUserAddress.UserAddress = "456 North Road";
fieldUserAddress.Update();

Assert.That(fieldUserAddress.GetFieldCode(), Is.EqualTo(" USERADDRESS  \"456 North Road\""));
Assert.That(fieldUserAddress.Result, Is.EqualTo("456 North Road"));

// This does not affect the value in the UserInformation object.
Assert.That(doc.FieldOptions.CurrentUser.Address, Is.EqualTo("123 Main Street"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.USERADDRESS.docx");
```

### See Also {#see-also}

* class [FieldUserAddress](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
