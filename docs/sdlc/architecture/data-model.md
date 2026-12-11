# Data Model

<!-- sdlc:auto:start entities -->
### note_client_model

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | string (uuid) | True | — | False |
| title | string | False | — | True |
| body | text (multi-line plain text) | False | — | False |
| created_at | string (ISO-8601) | False | — | False |
| updated_at | string (ISO-8601) | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
_No relationships recorded._
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  note_client_model {
    string__uuid_ id PK
    string title
    text__multi_line_plain_text_ body
    string__ISO_8601_ created_at
    string__ISO_8601_ updated_at
  }
```
<!-- sdlc:auto:end er-diagram -->
