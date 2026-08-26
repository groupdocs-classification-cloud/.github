<h1 align="center">☁️ GroupDocs.Classification Cloud</h1>

<h3 align="center">Document & Text Classification Cloud API</h3>

<p align="center">
  <strong>GroupDocs.Classification Cloud</strong> is an enterprise-grade REST API for classifying documents and raw text. Assign IAB-2, documents, or sentiment taxonomies to Word, PDF, OpenDocument, and plain text — with no third-party desktop software.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.cloud/classification/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.cloud/classification)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/classification/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.cloud/classification/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.cloud/category/classification/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.cloud/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.cloud/c/classification/17)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.cloud/cloud/trial/)


## 📂 Cloud SDKs & Repositories

SDKs are grouped by platform. Each example classifies a Word document from cloud storage using the [Documents Classification](https://docs.groupdocs.cloud/classification/documents-classification/) API. The same call is shown first as plain REST (cURL), then for each available SDK.

### 📡 cURL (REST API)

Call the Classification Cloud REST API directly (no SDK). Obtain a JWT from the token endpoint (`client_credentials`), then classify:

```bash
# Get JWT (Client Id / Client Secret from https://dashboard.groupdocs.cloud)
curl -v "https://api.groupdocs.cloud/connect/token" \
  -X POST \
  -d "grant_type=client_credentials&client_id=$CLIENT_ID&client_secret=$CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Accept: application/json"

# Classify document (IAB-2 / default taxonomy)
curl -v "https://api.groupdocs.cloud/v1.0/classification/classify" \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -d '{ "document": {"folder": "words/docx","name": "four-pages.docx" } }'
```

See more: [Documents Classification](https://docs.groupdocs.cloud/classification/documents-classification/) (cURL example). SDK samples below use `one-page.docx` from the published examples.

### 🌐 .NET (C#, ASP.NET)

.NET SDK for GroupDocs.Classification Cloud — .NET Core and .NET Framework.

* **[groupdocs-classification-cloud-dotnet](https://github.com/groupdocs-classification-cloud/groupdocs-classification-cloud-dotnet)** — SDK  
* **[groupdocs-classification-cloud-dotnet-samples](https://github.com/groupdocs-classification-cloud/groupdocs-classification-cloud-dotnet-samples)** — Examples

```csharp
var configuration = new Configuration
{
    AppSid = MyClientId,
    AppKey = MyClientSecret
};
var apiInstance = new ClassificationApi(configuration);
var request = new ClassifyRequest(new BaseRequest()
{
    Document = new FileInfo()
    {
        Name = "one-page.docx",
        Folder = ""
    },
},
bestClassesCount: "3");
ClassificationResponse response = apiInstance.Classify(request);
```

### 🐍 Python

Python SDK for the GroupDocs.Classification Cloud REST API.

* **[groupdocs-classification-cloud-python](https://github.com/groupdocs-classification-cloud/groupdocs-classification-cloud-python)** — SDK

```python
from groupdocsclassificationcloud import ClassificationApi, Configuration, BaseRequest, ClassifyRequest, FileInfo

configuration = Configuration(MyClientId, MyClientSecret)
api_instance = ClassificationApi(configuration=configuration)

request = ClassifyRequest(
    BaseRequest(document=FileInfo(name="one-page.docx", folder="")),
    3
)
response = api_instance.classify(request)
```

---

### Business Use Cases

* **Content routing** — Classify incoming Word/PDF files into IAB-2 topics for publishing workflows.
* **Document type detection** — Separate invoices, resumes, letters, and reports with the documents taxonomy.
* **Sentiment screening** — Score English, Chinese, German, or Spanish text as positive, negative, or neutral.
* **Inbox triage** — Batch-classify short texts before they reach support or moderation queues.
* **Compliance labeling** — Tag stored documents by topic before archival or e-discovery.

---

## 🔑 API Key & Authentication

Use **Client ID** and **Client Secret** from [GroupDocs Cloud Dashboard](https://dashboard.groupdocs.cloud) to authenticate. Set them in your SDK configuration (e.g. `Configuration`, `AppSid`/`AppKey`) before calling the API.

---

## ✅ Key Features & Benefits

| Feature | Description |
|--------|-------------|
| **Document classification** | Classify PDF, DOC/DOCX, ODT/OTT, RTF, and TXT from cloud storage. |
| **Raw text & batches** | Classify a single string or up to 10 texts in one request. |
| **IAB-2 taxonomy** | Map content to standard advertising/IAB-2 classes. |
| **Documents taxonomy** | Detect invoices, emails, resumes, reports, news, and more. |
| **Sentiment analysis** | Binary (Sentiment) or three-class (Sentiment3) scoring. |
| **Multilingual sentiment** | English, Chinese, German, and Spanish. |

---

## 🆘 Technical Support & Resources

| Resource | Link |
|----------|------|
| **Documentation** | [GroupDocs.Classification Cloud Docs](https://docs.groupdocs.cloud/classification/) — guides, API reference, and SDK usage. |
| **Support forum** | [GroupDocs Cloud Free Support Forum](https://forum.groupdocs.cloud/c/classification/17) — ask questions and report issues. |
| **Temporary license** | [Get a free trial](https://purchase.groupdocs.cloud/cloud/trial/) — full-feature evaluation. |
| **Live demo** | [GroupDocs.Classification apps](https://products.groupdocs.app/classification/family) — try classification in the browser. |
| **API reference** | [REST API Reference](https://reference.groupdocs.cloud/classification/) — Swagger/OpenAPI. |

---

## 🏷️ Tags

`document-classification` `text-classification` `iab2-taxonomy` `sentiment-analysis` `document-taxonomy` `pdf-classification` `word-classification` `nlp-api` `content-categorization` `batch-classification` `classification-sdk` `cloud-classification`
