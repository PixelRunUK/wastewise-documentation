# Authentication, Authorization, and User Management

## Overview

WasteWise uses stateless, JWT-based authentication. A user logs in
with an email/password pair, the backend issues a signed JWT, and that
token is sent on subsequent requests to prove identity and
role.

Authorization is role-based, enforced through ASP.NET Core's
`[Authorize(Roles = "...")]` attribute at the controller or action
level. User records live in the `Login` module (`LoginController`,
`LoginService`) and the `Admin` module (`AdminController`), both
operating on the same `UserEntity`.

## Login Flow


```mermaid
sequenceDiagram
    participant Client
    participant LoginController
    participant DbContext as DssDbContext
    participant LoginService
    participant Hasher as IPasswordHasher

    Client->>LoginController: POST /Login (username, password)
    LoginController->>DbContext: Users.SingleOrDefault(email)

    alt user not found
        DbContext-->>LoginController: null
        LoginController-->>Client: 400, "user not found"
    else user found
        DbContext-->>LoginController: UserEntity

        LoginController->>LoginService: AuthenticateUserAsync(username, password)
        LoginService->>DbContext: Users.Where(email, Enabled).FirstOrDefault
        DbContext-->>LoginService: UserEntity or null
        LoginService->>Hasher: VerifyHashedPassword(user, hash, password)
        Hasher-->>LoginService: result

        alt invalid credentials or disabled
            LoginService-->>LoginController: null
            LoginController-->>Client: 400, "invalid credentials"
        else authenticated
            LoginService-->>LoginController: UserEntity
            LoginController->>LoginService: Claims(user)
            LoginController->>LoginService: GenerateJSONWebToken(claims)
            LoginService-->>LoginController: JwtSecurityToken
            LoginController-->>Client: 200, LoginResponse (user, access_token, expires_in)
        end
    end
```


`POST /Login` (`LoginController.Login`) accepts a `LoginDto`
(`username`, `password`) and performs two steps:

1. It first looks up the user by email directly against
   `DssDbContext.Users`, so it can return a distinct `"user not
   found"` error if no account exists for that email.
2. It then calls `LoginService.AuthenticateUserAsync`, which
   independently re-queries the user (this time filtered to `Enabled`
   users only) and verifies the password with
   `IPasswordHasher<UserEntity>.VerifyHashedPassword`. A disabled
   account, or a wrong password, results in an `"invalid credentials"`
   error.

On success, the controller builds a `LoginResponse` containing the
user's public details (`UserEntityDto`), a signed JWT, its expiry in
seconds, and a fixed `token_type` of `"Bearer"`.


## JWT Generation

`LoginService.GenerateJSONWebToken` builds the token using
`System.IdentityModel.Tokens.Jwt`. The signing key is a symmetric
HMAC-SHA256 key read from `Jwt:Key` in configuration. The token's
issuer is read from `Jwt:Issuer`; the audience is also set to
`Jwt:Issuer`, not to the separate `Jwt:Audience` value present in
`appsettings.json`, so that configuration key is currently unused by
the token-generation code. Token lifetime is fixed at 8 hours
(`DateTime.Now.AddHours(8)`), hardcoded in the service rather than
read from configuration.

The token carries three claims, built by `LoginService.Claims`:
`ClaimTypes.NameIdentifier` (the user's `Id`), `ClaimTypes.Name` (the
user's email), and `ClaimTypes.Role` (the user's `Role` string). These
are the claims that `[Authorize(Roles = "...")]` checks against on
protected endpoints, and that `LoginController.Me` reads back via
`User.FindFirstValue`.

## Registration

`POST /Login/Register` accepts a `UserDto` (`username`/email and
`password`), checks for an existing user with
`LoginService.FindByUsernameAsync`, and if none exists, calls
`LoginService.Register`. Registration always assigns the fixed role
`"User"`, regardless of any role information the client might send:
the role is passed as a literal from the controller
(`loginService.Register(userDto, "User")`), not taken from the request
body. The password is hashed with
`IPasswordHasher<UserEntity>.HashPassword` before being stored.

## Authorization

Authorization is role-based and declarative, using `[Authorize(Roles =
"...")]`:

- `LoginController.Me` allows both `"Admin"` and `"User"` roles.
- `AdminController` is restricted to `"Admin"` at the class level,
  applying to every action in the controller.
- `LoginController.Login` and `LoginController.Register` are
  explicitly `[AllowAnonymous]`.

`Startup.cs` shows the middleware ordering (`UseAuthentication()`
before `UseAuthorization()`, both before routing is mapped).

## Authorization Policies

`IoC/Authorization.cs` defines two named authorization policies
through `AddAuthorizationBuilder`: `AdminOnly`
(`RequireRole("Admin")`) and `Users` (`RequireRole("User")`).

These policies are registered at startup (`DefinePolicies`, an
extension on `WebApplicationBuilder`), but they are not the mechanism
used by the controllers reviewed for this page: `LoginController` and
`AdminController` apply role checks directly through `[Authorize(Roles
= "Admin")]` / `[Authorize(Roles = "Admin,User")]`, rather than
through `[Authorize(Policy = Authorization.AdminOnly)]` or
`[Authorize(Policy = Authorization.Users)]`. Whether the named
policies are consumed elsewhere in the codebase is not established by
the files reviewed so far.

`IoC/Authorization.cs` defines authorization policies only. It does
*not* configure the JWT bearer authentication scheme itself (signing
key validation, issuer/audience validation, clock skew, and so on):
that setup would be an `AddAuthentication().AddJwtBearer(...)` call,
most likely in `Registration.cs` or `CompositionRoot.cs`, neither of
which has been reviewed for this page. If that configuration needs to
be documented, that is the file to provide next.

## User Model

`UserEntity` (in `Models/UserEntity.cs`) is a flat, immutable record:
`Id` (`Guid`), `Email`, `Password` (hashed), `Role` (a plain string,
e.g. `"Admin"` or `"User"`), and `Enabled` (`bool`). It is mapped to
the `users` table by `UserTypeConfiguaration`, which also enforces a
unique index on `Email`. This is the model actually used throughout
the authentication and authorization flow described above.

## Role and UserRoleMap

Separately from `UserEntity.Role`, the codebase also defines a `Role`
entity (`Rolename`, `Isactive`) and a `UserRoleMap` entity (`UserId`,
`RoleId`, `Isactive`), both inheriting from `BaseModel` and both
registered as `DbSet`s on `DssDbContext`. As covered on the Data
Access Layer page, `DssDbContext.SeedDataAsync` uses `Role` to seed a
single `"Admin"` role row on startup. Outside of that seeding step,
neither `Role` nor `UserRoleMap` is referenced by the login,
registration, or authorization code shown on this page: role checks,
JWT claims, and `[Authorize(Roles = "...")]` all operate on the plain
`Role` string stored on `UserEntity`, not on this relational
model.

## User Management (Admin)

`AdminController`, restricted to the `"Admin"` role, exposes
CRUD-style endpoints over `UserEntity`:

| Operation                           | Purpose                  |
|-------------------------------------|--------------------------|
|                                     |                          |
| `GET admin/users`                   | List all users           |
| `GET admin/users/{id:guid}`         | A single user's details  |
| `PUT admin/users/{id:guid}/enabled` | Toggles `Enabled`        |
| `PUT admin/users/{id:guid}`         | Edits `Email` and `Role` |
| `DELETE admin/users/{id}`           | Deletes a user           |

All endpoints return `UserEntityDto` (via the same
`LoginService.ToDto` used by the login flow), except delete
confirmation, which returns the raw `UserEntity`. Update operations
use EF Core's `with` expression to build a modified copy of the
immutable `UserEntity` record, detach the original tracked instance,
and call `Update` on the copy.

