---
title: "License"
second_title: "Aspose.Words for .NET"
description: "Unlock the full potential of Aspose.Words with our License class. Easily manage licensing for seamless document processing and enhanced functionality."
type: docs
url: "/net/aspose.words/license/"
source_url: "https://reference.aspose.com/words/net/aspose.words/license/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:19+00:00"
---
## License class {#license-class}

Provides methods to license the component.

To learn more, visit the [Licensing and Subscription](https://docs.aspose.com/words/net/licensing/) documentation article.

```csharp
public class License
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [License](license/)() | Initializes a new instance of this class. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [SetLicense](../../aspose.words/license/setlicense/#setlicense)(*Stream*) | Licenses the component. |
| [SetLicense](../../aspose.words/license/setlicense/#setlicense_1)(*string*) | Licenses the component. |

## Examples {#examples}

Shows how to initialize a license for Aspose.Words using a license file in the local file system.

```csharp
#if CPLUSPLUS
            string testLicenseFileName = "Aspose.Total.C++.lic";
#else
            string testLicenseFileName = "Aspose.Total.NET.lic";
#endif

            // Set the license for our Aspose.Words product by passing the local file system filename of a valid license file.
            string licenseFileName = Path.Combine(LicenseDir, testLicenseFileName);

            License license = new License();
            license.SetLicense(licenseFileName);

            // Create a copy of our license file in the binaries folder of our application.
            string licenseCopyFileName = Path.Combine(AssemblyDir, testLicenseFileName);
            File.Copy(licenseFileName, licenseCopyFileName);

            // If we pass a file's name without a path,
            // the SetLicense will search several local file system locations for this file.
            // One of those locations will be the "bin" folder, which contains a copy of our license file.
            license.SetLicense(testLicenseFileName);
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
