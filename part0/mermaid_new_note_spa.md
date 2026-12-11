```mermaid

sequenceDiagram
    participant browser
    participant server

    Note right of browser: The SPA page is already loaded

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: 201, {"message":"note created"}
    deactivate server

    Note right of browser: No redirect, no reload, no further requests

```
