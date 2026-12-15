# DNS Propagation Checker API - PHP Package

DNS Propagation Checker is a DNS checker API that verifies if DNS changes have propagated across multiple global DNS servers. It queries DNS servers worldwide to show the current state of your DNS records.

## Installation

Install via Composer:

```bash
composer require apiverve/dnspropagation
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Dnspropagation\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'domain' => 'google.com',
    'type' => 'A'
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Dnspropagation\Client;
use APIVerve\Dnspropagation\Exceptions\APIException;
use APIVerve\Dnspropagation\Exceptions\ValidationException;

try {
    $response = $client->execute(['domain' => 'google.com', 'type' => 'A']);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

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

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/dnspropagation?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/dnspropagation?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/dnspropagation?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
