git graph diagrams
```mermaid
gitGraph TB:
    checkout main
    commit tag:"v0.0.1"
    branch develop
    commit
    branch feature-
    commit
    checkout develop
    commit

    checkout main
    branch hotfix- order: 0
    commit
    checkout main
    merge hotfix- tag:"v0.0.2"

    checkout feature-
    commit
    checkout develop
    merge feature-
    commit
    branch release- order: 1
    commit
    checkout develop
    commit
    checkout main
    merge release- tag:"v0.2.0"

```

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server/API
    participant D as Database

    U->>B: Go to www.copadekuutio.com
    B->>+S: GET /
    S-->>B: Return "index.html"

    %%clarify what AJAx is and what data is being fetched
    activate B
    B->>+S: AJAX w/cookies
    S->>+D: Fetch e.g. tournament, user data...
    D-->>-S: 
    S-->>-B: Sanitized data
    deactivate B

    B-->>U: Render html with embedded data
```

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server/API
    participant O as Google OAuth2.0
    participant D as Database

    U->>B: Go to www.copadekuutio.com/login
    B->>S: 1. GET /login

    S-->>B: Redirect to authorization server

    B->>O: 2. Request authorization code (AC)
    O-->>B: Redirect to Google login page

    B->>O: 3. Authenticate via Google account

    break if the authentication fails
        O-->>S: Reason for failure
        S-->>B: Redirect to login failed page
    end

    O-->>S: Redirect to callback URL with AC
    S->>O: 4. Exchange AC for an access token and user profile 
    O-->>S: Respond with token and profile

    alt user does not exist in database
        S->>D: Save user to database
    else user already registered
        S->>D: Request user from database
        D-->>S: User profile
    end

    S-->>B: Store session cookie, redirect to home page

    B-->>U: Render home page with user detail 
```