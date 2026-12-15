# DNS Propagation Checker API

DNS Propagation Checker is a DNS checker API that verifies if DNS changes have propagated across multiple global DNS servers. It queries DNS servers worldwide to show the current state of your DNS records.

[![npm version](https://img.shields.io/npm/v/@apiverve/dnspropagation.svg)](https://www.npmjs.com/package/@apiverve/dnspropagation)

This is a JavaScript wrapper for the [DNS Propagation Checker API](https://apiverve.com/marketplace/dnspropagation?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Installation

Using npm:
```shell
npm install @apiverve/dnspropagation
```

Using yarn:
```shell
yarn add @apiverve/dnspropagation
```

---

## Configuration

Before using the DNS Propagation Checker API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Quick Start

[Get started with the Quick Start Guide](https://docs.apiverve.com/quickstart?utm_source=npm&utm_medium=referral&utm_content=readme)

The DNS Propagation Checker API documentation is found here: [https://docs.apiverve.com/ref/dnspropagation](https://docs.apiverve.com/ref/dnspropagation?utm_source=npm&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```javascript
const dnspropagationAPI = require('@apiverve/dnspropagation');
const api = new dnspropagationAPI({
    api_key: '[YOUR_API_KEY]'
});
```

---

## Usage

---

### Perform Request

Using the API is simple. All you have to do is make a request. The API will return a response with the data you requested.

```javascript
var query = {
  domain: "google.com",
  type: "A"
};

api.execute(query, function (error, data) {
    if (error) {
        return console.error(error);
    } else {
        console.log(data);
    }
});
```

---

### Using Promises

You can also use promises to make requests. The API returns a promise that you can use to handle the response.

```javascript
var query = {
  domain: "google.com",
  type: "A"
};

api.execute(query)
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        console.error(error);
    });
```

---

### Using Async/Await

You can also use async/await to make requests. The API returns a promise that you can use to handle the response.

```javascript
async function makeRequest() {
    var query = {
  domain: "google.com",
  type: "A"
};

    try {
        const data = await api.execute(query);
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

---

## Example Response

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

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## Updates

Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=npm&utm_medium=referral&utm_content=readme) and [Privacy Policy](https://apiverve.com/privacy?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
