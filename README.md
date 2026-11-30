`
# SimpleNotes API — v1.0 (with titles)

A minimal Node.js and Express API for creating and listing notes.

## Requirements

- Node.js 18+

## Run locally

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the application:

   ```bash
   node index.js
   ```

4. The API is available at:

   http://localhost:3000

## Endpoints

### GET /notes

Returns all notes.

### POST /notes

Creates a new note.

Example JSON body:

```json
{
  "text": "Learn DevOps",
  "title": "My first note"
}
```

The title is optional. If no title is provided, it defaults to "Untitled".

## Technologies

- Node.js
- Express
- Git
- GitHub
