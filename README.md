## fullstackcourse-UH
# Full Stack Coursework for University of Helsinki using React
*Currently In Progress*

## Part0:
Diagrams showing network communications flow for web application
```mermaid
sequenceDiagram
    participant browser
    participant server
    
    Note right of browser: A user submits the form to save a new note

    Note right of browser: The browser executes the callback function that saves the new note<br/> locally and rerenders the notes, then sends the new note to the<br/> server as JSON data

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: Status Code: 201 (Created New Entry in Notes Array)
    deactivate server
```
