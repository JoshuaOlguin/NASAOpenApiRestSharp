# NASA NeoWs API Testing with C#, NUnit and RestSharp

[![NASA API Tests](https://github.com/JoshuaOlguin/NASAOpenApiRestSharp/actions/workflows/dotnet.yml/badge.svg)](https://github.com/JoshuaOlguin/NASAOpenApiRestSharp/actions/workflows/dotnet.yml)

API test automation project for the **NeoWs (Near Earth Object Web Service)** from [NASA Open APIs](https://api.nasa.gov), built with **C#**, **NUnit** and **RestSharp** and executed automatically with **GitHub Actions**.

> The same API is also covered with Playwright and TypeScript in [NASAOpenApiPlaywright](https://github.com/JoshuaOlguin/NASAOpenApiPlaywright).

## Endpoints covered

| Endpoint | Description | Path |
|---|---|---|
| **Neo Feed** | Near earth asteroids by date range | `/neo/rest/v1/feed` |
| **Neo Lookup** | Asteroid details by NASA JPL small body id | `/neo/rest/v1/neo/{id}` |
| **Neo Browse** | Paginated list of all known near earth asteroids | `/neo/rest/v1/neo/browse` |

## Test coverage (16 tests)

**Positive tests (3)**
- `NeoFeed_ReturnsAsteroidsByDateRange`
- `NeoLookup_ReturnsAsteroidById`
- `NeoBrowse_ReturnsPaginatedAsteroids`

**Negative tests (13)**
- `400 Bad Request` for an invalid date range.
- `403 Forbidden` for a missing or invalid API key (Feed, Look Up and Browse).
- `404 Not Found` when the asteroid id does not exist.
- Invalid `start_date` values (parameterized tests): wrong format (`DD-MM-YYYY`), slash separators, non-date text, month out of range and non-existent date (Feb 30).

Responses are deserialized into typed models (`/Models`) and validated for status code, headers and body structure.

## Tech stack

- C# / .NET 8
- [NUnit](https://nunit.org)
- [RestSharp](https://restsharp.dev)
- `System.Text.Json`
- GitHub Actions (CI)

## Project structure

```
.
├── .github/workflows/dotnet.yml       # CI pipeline
└── NASAOpenApiRestSharp/
    ├── Models/                        # Typed models for API responses
    │   ├── Common/                    # Shared models (diameter, orbital data, errors...)
    │   ├── NeoBrowse/
    │   ├── NeoFeed/
    │   └── NeoLookup/
    └── Tests/
        ├── NasaApiTestBase.cs         # Base class: RestClient, API key and helpers
        ├── NasaOpenApiPositiveTests.cs
        └── NasaOpenApiNegativeTests.cs
```

## Getting started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- A free NASA API key from [api.nasa.gov](https://api.nasa.gov)

### Installation

```bash
git clone https://github.com/JoshuaOlguin/NASAOpenApiRestSharp.git
cd NASAOpenApiRestSharp
dotnet restore
```

### Configure the API key

The tests read the key from the `NASA_API_KEY` environment variable. If it is missing, the tests fail with the message `Missing environment variable: NASA_API_KEY`.

**Windows (permanent, user level)**

```powershell
setx NASA_API_KEY "your_api_key"
```

Close and reopen your terminal and IDE (Visual Studio, Rider, VS Code), because they only read the variable when they start.

**PowerShell (current session only)**

```powershell
$env:NASA_API_KEY="your_api_key"
```

**Bash / macOS / Linux (current session only)**

```bash
export NASA_API_KEY="your_api_key"
```

> Never commit your API key to the repository.

### Run the tests

```bash
dotnet test
```

Run a subset of tests by name:

```bash
dotnet test --filter "FullyQualifiedName~NeoFeed"
```

You can also run them from the **Test Explorer** in Visual Studio.

## Continuous integration

The workflow in `.github/workflows/dotnet.yml` runs on every push and pull request to `main` or `master`, and can also be triggered manually (`workflow_dispatch`).

Steps:

1. Checkout and .NET 8 setup.
2. Restore dependencies and build in `Release`.
3. Run the tests, using the `NASA_API_KEY` repository secret, and generate a `.trx` report.
4. Publish a **test summary** (status, test name, duration and error) in the run page.
5. Upload the `.trx` results as an artifact (kept for 30 days).

To run it in your own fork, add a repository secret named `NASA_API_KEY` under **Settings → Secrets and variables → Actions**.

## Author

**Joshua Olguin**  
[GitHub](https://github.com/JoshuaOlguin)
