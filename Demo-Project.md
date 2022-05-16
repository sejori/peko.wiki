Today we are going to be writing and deploying a demo (but feature-rich!) full-stack web application using only JavaScript with Peko on Deno + Deno Deploy 💫

```mermaid
sequenceDiagram
    participant Browser Client
    participant Peko Service
    participant Data Services
    Browser Client->>Peko Service: Request HTML
    Peko Service->>Data Services: Request Data 
    Peko Service->>Peko Service: OR Find internal cached Data
    Data Services->>Peko Service: Respond Data
    Peko Service->>Peko Service: Render HTML / Find cached HTML Response
    Peko Service->>Browser Client: Respond HTML
    Browser Client->>Browser Client: Parse HTML & Diplay Result
    Browser Client->>Peko Service: Request JS/CSS/Fonts/Images/...
    Peko Service->>Browser Client: Respond JS/CSS/Fonts/Images/...
    Browser Client->>Browser Client: Hydrate HTML with assets
```


