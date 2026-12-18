## MODIFIED Requirements

### Requirement: Quick capture from an external trigger
The system SHALL expose a capture endpoint that accepts a note's content (and optionally a type) from an external trigger, such as an iOS Shortcut invoked from the system share sheet, without requiring the user to open the app first. A note created through this endpoint SHALL enter the user's inbox (spec `bandeja`).

#### Scenario: Capture via external trigger
- **WHEN** an authenticated request to the quick-capture endpoint includes text or a URL
- **THEN** the system creates a note from that content, retrievable the next time the user opens the app

#### Scenario: Quick capture lands in the inbox
- **WHEN** a user captures a URL through the quick-capture endpoint
- **THEN** the resulting bookmark appears in that user's inbox until they process it
