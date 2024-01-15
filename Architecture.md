## General SPA architecture
As mentioned, Copa is a single-page application (SPA), meaning that the routing to different pages (moving between URLs) actually occurs client-side. In turn, the back-end/server acts as an API, allowing front-end Javascript requests to fill in dynamic information. This may sound confusing, but refer to the diagram below for an example.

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

Here, the user first opens the Copa home page in the browser, upon which that page (index.html) is returned by the server. All subsequent navigation and requests (e.g. to show upcoming matches, team profiles, etc.) will be dispatched from the client/browser to the API. It's the task of the API to find that information in the database and retrieve it to the user, where it will be placed in an appropriate location in the web page.

## User authentication and authorization
A more intricate flow of HTTP requests occurs when the user tries to login/register for the application. In this case, a third party--namely a Google server--is involved to fulfill the OAuth2.0 protocol. 

> [!NOTE] 
> Using OAuth2.0 via Google removes the need for proprietary management of passwords and logins, which is something I didn't want to venture into because of security risks/leaks. At the same time, it means the app sees the user's Google profile details (see below for exact specs), and potentially excludes those without a Google account (though this is rare nowadays).

A lot of the nitty-gritty of the OAuth2.0 protocol is handled by passport-js. Thus, it is not crucial to understand this part of the app, but I was curious to understand and so documented the steps anyways.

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

In short, logging in redirects the user to an official Google login page, after which they sign in in the same way as to their Google account. This response is ultimately used to receive an access token and user profile details (e.g. name, avatar etc.). 

Next, Copa checks if a user with that unique Google ID already exists in the Copa database, and if not, creates one with the username provided by Google. Crucially, it is possible to change your username for Copa afterwards, and at no other point is your Google ID disclosed. Passwords or any other sensitive data _never_ pass through Copa. 