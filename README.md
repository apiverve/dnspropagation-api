# [DNS Propagation Checker API](https://apiverve.com/marketplace/dnspropagation?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

DNS Propagation Checker is a DNS checker API that verifies if DNS changes have propagated across multiple global DNS servers. It queries DNS servers worldwide to show the current state of your DNS records.

The DNS Propagation Checker API provides a simple, reliable way to integrate dns propagation checker functionality into your applications. Built for developers who need production-ready dns propagation checker capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/dnspropagation?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/dnspropagation?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/dnspropagation)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.DNSPropagationChecker)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-dnspropagation/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_dnspropagation)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/dnspropagation)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_dnspropagation)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callDNSPropagationCheckerAPI() {
    try {
        const params = new URLSearchParams({
            domain: 'google.com',
            type: 'A'
        });

        const response = await fetch(`https://api.apiverve.com/v1/dnspropagation?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callDNSPropagationCheckerAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/dnspropagation?domain=google.com&type=A" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/dnspropagation
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/dnspropagation) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.DNSPropagationChecker
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.DNSPropagationChecker) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-dnspropagation
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-dnspropagation/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_dnspropagation
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_dnspropagation) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/dnspropagation
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/dnspropagation) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_dnspropagation
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_dnspropagation) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:dnspropagation-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/dnspropagation-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [DNS Propagation Checker API](https://apiverve.com/marketplace/dnspropagation?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/dnspropagation](https://docs.apiverve.com/ref/dnspropagation)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The DNS Propagation Checker API is commonly used for:

- **Web Applications** - Add dns propagation checker features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with dns propagation checker capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the DNS Propagation Checker API:

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "domain": "google.com",
    "recordType": "A",
    "propagationComplete": true,
    "consistentAnswers": false,
    "authoritativeServer": "ns3.google.com",
    "authoritativeRecords": [
      "74.125.132.100",
      "74.125.132.101",
      "74.125.132.102",
      "74.125.132.113",
      "74.125.132.138",
      "74.125.132.139"
    ],
    "serversChecked": 10,
    "serversResponded": 10,
    "uniqueResponses": 34,
    "results": [
      {
        "server": "Google",
        "location": "United States",
        "ip": "8.8.8.8",
        "success": true,
        "records": [
          "64.233.181.100",
          "64.233.181.101",
          "64.233.181.102",
          "64.233.181.113",
          "64.233.181.138",
          "64.233.181.139"
        ],
        "error": null,
        "responseTime": 4,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Cloudflare",
        "location": "Global",
        "ip": "1.1.1.1",
        "success": true,
        "records": [
          "142.251.215.142"
        ],
        "error": null,
        "responseTime": 28,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "OpenDNS",
        "location": "United States",
        "ip": "208.67.222.222",
        "success": true,
        "records": [
          "64.233.181.100",
          "64.233.181.101",
          "64.233.181.102",
          "64.233.181.113",
          "64.233.181.138",
          "64.233.181.139"
        ],
        "error": null,
        "responseTime": 27,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Quad9",
        "location": "Global",
        "ip": "9.9.9.9",
        "success": true,
        "records": [
          "173.194.208.100",
          "173.194.208.101",
          "173.194.208.102",
          "173.194.208.113",
          "173.194.208.138",
          "173.194.208.139"
        ],
        "error": null,
        "responseTime": 12,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Control D",
        "location": "Global",
        "ip": "76.76.2.0",
        "success": true,
        "records": [
          "142.251.32.14"
        ],
        "error": null,
        "responseTime": 13,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Level3",
        "location": "United States",
        "ip": "4.2.2.1",
        "success": true,
        "records": [
          "142.251.210.110"
        ],
        "error": null,
        "responseTime": 13,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Verisign",
        "location": "United States",
        "ip": "64.6.64.6",
        "success": true,
        "records": [
          "142.251.211.14"
        ],
        "error": null,
        "responseTime": 12,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "DNS4EU",
        "location": "Europe",
        "ip": "86.54.11.100",
        "success": true,
        "records": [
          "142.250.140.100",
          "142.250.140.101",
          "142.250.140.102",
          "142.250.140.113",
          "142.250.140.138",
          "142.250.140.139"
        ],
        "error": null,
        "responseTime": 105,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Yandex",
        "location": "Russia",
        "ip": "77.88.8.8",
        "success": true,
        "records": [
          "142.251.13.100",
          "142.251.13.101",
          "142.251.13.102",
          "142.251.13.113",
          "142.251.13.138",
          "142.251.13.139"
        ],
        "error": null,
        "responseTime": 172,
        "status": "NOERROR",
        "matchesAuthoritative": true
      },
      {
        "server": "Hurricane Electric",
        "location": "United States",
        "ip": "74.82.42.42",
        "success": true,
        "records": [
          "173.194.47.100",
          "173.194.47.101",
          "173.194.47.102",
          "173.194.47.113",
          "173.194.47.138",
          "173.194.47.139"
        ],
        "error": null,
        "responseTime": 12,
        "status": "NOERROR",
        "matchesAuthoritative": true
      }
    ]
  }
}
```

---

## Support & Community

- 🏠 **API Home**: [DNS Propagation Checker API](https://apiverve.com/marketplace/dnspropagation?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
