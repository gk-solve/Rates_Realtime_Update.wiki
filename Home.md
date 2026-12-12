# Architecture

Front-end URL
https://webapprealtimersa.z6.web.core.windows.net

```mermaid
flowchart TB
    Browser["Browser<br/>index.html"]
    Storage["Azure Storage<br/>Static website"]
    APIM["Azure API Management<br/>rates API"]
    GetFn["Azure Function<br/>GetInterestRates"]
    UpdateFn["Azure Function<br/>UpdateInterestRates"]
    NegotiateFn["Azure Function<br/>NegotiateSignalR"]
    SQL[("Azure SQL Database<br/>InterestRatesDB")]
    SignalR["Azure SignalR Service<br/>hub: rates"]

    Browser -->|"Loads the static page"| Storage
    Browser -->|"GET /rates/"| APIM
    APIM -->|"GET /api/GetInterestRates"| GetFn
    GetFn -->|"Read rates"| SQL

    Browser -->|"POST /rates/update"| APIM
    APIM -->|"POST /api/UpdateInterestRates"| UpdateFn
    UpdateFn -->|"Update changed rates"| SQL
    UpdateFn -->|"Publish rateUpdated event"| SignalR

    Browser -->|"Request connection details"| NegotiateFn
    NegotiateFn -->|"Negotiate connection"| SignalR
    SignalR -->|"Push rateUpdated event"| Browser
```
