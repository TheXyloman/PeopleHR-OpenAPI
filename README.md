# PeopleHR OpenAPI Specification

An OpenAPI 3.0.3 specification for the **PeopleHR API v3.1** – a comprehensive HR management system integration platform.

> ⚠️ **Work in Progress**  
> This repository contains an ongoing effort to convert the PeopleHR Swagger format into a fully compliant, supported OpenAPI Standard version. The specification is being refined to ensure compatibility and completeness.

## About

This repository contains the complete OpenAPI specification for PeopleHR, enabling seamless integration with HR systems and applications. The API allows you to manage employee data, salaries, leave, absences, documents, and more across your organization.

- **API Version:** 3.1
- **OpenAPI Standard:** 3.0.3
- **Live Server:** https://api.peoplehr.net/v3.1

## Features

The PeopleHR API provides endpoints for:

- **Employee Management** – Create, read, update employee details (Status: ACTIVE, LEAVER_MARKED, LEFT, DELETED)
- **Salary Records** – Manage employee compensation and salary information
- **Holiday/Leave Management** – Track and manage employee time off
- **Absence Records** – Monitor employee absences
- **Document Management** – Handle employee documents
- **And more** – Additional HR management capabilities

## Quick Start

### Prerequisites

- A valid PeopleHR account
- An API key (request from your system administrator via Settings)

### Getting Your API Key

1. Log in to your PeopleHR account
2. Go to **Settings**
3. Request an API key from your system administrator
4. Keep your key secure – never share it publicly

### Making Your First Request

All API requests require two key fields:

```json
{
  "APIKey": "your-api-key-here",
  "Action": "GetEmployee"
}
```

**Base URL:** `https://api.peoplehr.net/v3.1`

### Response Format

The API returns standardized JSON responses:

```json
{
  "IsError": false,
  "Status": 0,
  "Message": "Success",
  "Result": { }
}
```

## Authentication

The PeopleHR API uses **API Key authentication**:

- Pass your API key in the request body as the `APIKey` field
- The `Action` field specifies which operation to perform
- Keep your API key confidential

### Status Codes

| Status | Meaning |
|--------|---------|
| 0 | Success |
| 1 | API key missing |
| 2 | Invalid API key |
| 3 | Action missing |
| 4 | Invalid action |
| 5 | Validation error |
| 6 | Server error |
| 7 | No JSON data |
| 8 | No form data |
| 9 | Invalid JSON |
| 10 | No record found |

## Rate Limiting

- **Rate Limit:** 30 API calls per minute from a specific IP address
- Plan your integrations accordingly to avoid hitting this limit

## Developer Resources

### Official Documentation
- **HTML Examples:** https://help.peoplehr.com/en/articles/981415-api-html-examples
- **Postman Collection:** http://intercom.help/peoplea-apps/api-and-integration/api-using-postman
- **Developer Workbench:** https://api.peoplehr.net/pages/functional

### Sandbox Environment

Want to test before going live? Email **customerservices@peoplehr.com** to set up a sandbox account.

## Support

- **Website:** https://www.peoplehr.com/
- **Email:** customerservices@peoplehr.com
- **Terms of Service:** https://www.peoplehr.com/terms.html

## Usage

### Option 1: Swagger UI
Import `PeopleHR.json` into [Swagger Editor](https://editor.swagger.io/) to explore the full API interactively.

### Option 2: API Client Tools
- **Postman:** Import the specification and test endpoints with built-in tools
- **Insomnia:** Load the OpenAPI spec for request building and testing
- **cURL:** Use the specification as a reference for manual requests

### Option 3: Code Generation
Generate client libraries in your preferred language:

```bash
# Example with OpenAPI Generator
openapi-generator-cli generate -i PeopleHR.json -g python -o ./client
```

## License

Licensed under the PeopleWeb License. See [terms](https://www.peoplehr.com/terms.html) for details.

## Contact

For API support and inquiries, contact PeopleWeb at:
- **Email:** customerservices@peoplehr.com
- **Website:** https://www.peoplehr.com/

---

**Last Updated:** April 2026  
**API Version:** 3.1
