# Authentication (Frontend)

Frontend authentication is built on the Redux `auth` reducer already
covered on the [State Management page](StateManagement.md), a
modal-style `Login` component, a separate full-page `Register`
component, and `AuthHeader`, rendered on every page through
`GlobalLayout`.

Both `Login` and `Register` call the `doLogin`/`doRegistration`
functions from `services/LoginService.js` (covered on the API
Integration page), which hit the backend's `Login/Login` and
`Login/Register` endpoints.


```mermaid
sequenceDiagram
    participant User
    participant AuthHeader
    participant Login
    participant LoginService as services/LoginService.js
    participant Redux

    User->>AuthHeader: click "Login"
    AuthHeader->>Login: render (isOpen=true)
    User->>Login: submit credentials
    Login->>LoginService: doLogin(username, password)
    LoginService-->>Login: LoginResponse (user, access_token, expires_in, token_type)
    Login->>Redux: dispatch(loginSuccess(response))
    Note over Redux: state.auth.user = full LoginResponse
    Login->>Login: navigate("/") or onLogin()
    Login->>AuthHeader: onClose()

    Note over User,Login: Direct navigation to /login renders &lt;Login /&gt; with no isOpen prop, showing nothing
```


## Actions & Reducer

`authentication/ActionTypes.js` defines three constants: 

- `LOGIN_SUCCESS`
- `LOGOUT_SUCCESS`
- `RESET_STATE`

`authentication/AuthActions.js` exposes two action creators,
`loginSuccess(userData)` and `logoutSuccess()`, dispatching
`LOGIN_SUCCESS` and `LOGOUT_SUCCESS` respectively. 

`RESET_STATE` is defined but not handled by `AuthReducer`'s `switch`
statement, as already noted on the [State Management
page](StateManagement.md).

## Login Component

`components/login/login.tsx` is a modal, controlled by
`isOpen`/`onClose` props, with two tabs (`Sign In`, `Register`) in a
single component.

### Sign In Tab

On submit, it calls `doLogin({ username, password })`. On success, it
shows a success alert, then after a 1.5 second delay dispatches
`loginSuccess(res.data)`, where `res.data` is the backend's full
`LoginResponse` (`{ user, access_token, expires_in, token_type }`, as
covered on the backend Authentication page). This is stored as-is
under `state.auth.user`, which explains the nested access pattern seen
elsewhere: `Interceptor.js` reads `state.auth.user.access_token`
directly, and `AuthHeader` reads `state.auth.user.user` to get to the
actual user object (`{ id, userName, role, enabled }`) inside it.

After dispatching, it calls the `onLogin` prop if one was passed, otherwise navigates to `/`, then closes the modal.

### Register Tab

The same component's Register tab validates that the two password
fields match, checks the email format with a regex, and requires a
password of at least 6 characters, all client-side before calling
`doRegistration({ username, password, confirmPassword })`. On success,
it switches back to the Sign In tab and clears the register fields
after 1.5 seconds; it does not log the user in automatically; they
still submit through the Sign In tab afterward.

## Standalone Register Page

`components/registration/Register.jsx` is a second, independent
registration form, rendered as a full page rather than a modal tab,
built with `react-hook-form` instead of local `useState`. It collects
`fullName`, `username`, `password`, and `confirmPassword`, and submits
the raw form data to `doRegistration(data)`.

Its `username` field is validated with a pattern requiring at least
one letter, one digit, and one special character (the same shape of
rule used for its password field), rather than an email-format check;
the Sign In modal's inline Register tab, by contrast, validates the
equivalent field with an actual email regex. The two registration
forms enforce different rules for what is, on the backend, the same
`Email` field.

On success, `Register.jsx` calls `navigate("/login")`, and its "Back to login" button links to `/login` as well.

## AuthHeader

`AuthHeader`, rendered by `GlobalLayout` on every route, reads
`isLoggedIn` and `user` (`state.auth.user?.user`) from Redux. When
logged in, it shows a welcome message with the user's `userName`, a
"My analysis" button (navigating to `/welcome`), and a Logout button
(dispatching `logoutSuccess()`). When not logged in, it shows a Login
button, unless the current route is `/start`, in which case nothing is
shown. Clicking Login sets local state to open the `Login` modal,
passed as `<Login isOpen={isLoginOpen} onClose={handleCloseLogin} />`,
with no `onLogin` prop, so a successful login from here falls back to
`navigate("/")`.

## Notes for Maintainers

`AppRouter.jsx`'s `/login` route renders `<Login />` with no props at all. `Login` returns `null` when `isOpen` is not truthy (`if (!isOpen) return null;`), and no `isOpen` prop is passed on that route, so navigating directly to `/login` (including via `Register.jsx`'s `navigate("/login")` call and its "Back to login" link) renders nothing. The only path that actually opens `Login` and shows its form is `AuthHeader`'s Login button, which renders `Login` as a modal with `isOpen` explicitly set to `true`.
