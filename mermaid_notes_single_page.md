```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: POST user input to https://fullstack-exampleapp.herokuapp.com/new_note
    activate server
    server-->>browser: HTTP status code 302 - URL redirect
    deactivate server

    browser->>server: GET /notes
    activate server
    server-->>browser: main.css
    server-->>browser: main.js
    server-->>browser: data.json
    deactivate server
```