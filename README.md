## fullstackcourse-UH
# Full Stack Coursework for University of Helsinki using React
*Currently In Progress*

## Part 0:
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

## Part 1:
Learning React Basics through building simple applications.
- CourseInfo:
    - Stores course info into a Javascript object
- Anecdotes:
    - Generates random anecdotes, and displays most voted anecdote below.
      ![](https://fullstackopen.com/static/3e8638efbbbbcabac7bb79466ab3a5f6/5a190/20a.png)
- Unicafe:
    - App where user gives feedback and is shown statistics about the stored feedback
    ![](https://fullstackopen.com/static/a74acccc17aafb02b3801ffa1fcc0fdc/5a190/16e.png)

## Part 2:
Interacting with data stored in a remote backend server
- CourseInfo:
    - Displays this curriculum's details
      ![](https://fullstackopen.com/static/8c1ce3363ec056cd15c5edacbeec3370/5a190/10e.png)
- DataForCountries
    - Interact with an api for country data to display searched country information
    - Added a weather api to get the weather from the country's capital
      ![](https://fullstackopen.com/static/dd60431bb19bb4e148ae621e3dedcceb/5a190/19x.png)
- ThePhonebook
    - Store and fetch contact info from a database
      ![](https://fullstackopen.com/static/591ebc9e0e2dc651c0d2877efd763a59/5a190/24e.png)

## Part 3: (*Work In Progress*)
Implementing a REST API in Node.js storing website data in a database
- PhonebookBackend
    - *WIP*
