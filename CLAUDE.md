# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NuvTools.Security.Identity is a modular library suite for ASP.NET Identity integration targeting .NET 8, .NET 9, .NET 10, and .NET 11 (`net8.0;net9.0;net10.0;net11.0`). The solution consists of four NuGet packages that provide identity models, permission-based authorization, user management services, and Entity Framework Core persistence.

- **src/NuvTools.Security.Identity.Models** - Base models, form DTOs, and API models with localized validation
- **src/NuvTools.Security.Identity** - Permission-based authorization with dynamic policy provider
- **src/NuvTools.Security.Identity.AspNetCore** - User management service, email/password workflows, and role extensions
- **src/NuvTools.Security.Identity.EntityFrameworkCore** - Identity DbContext with transaction management and batch operations

All libraries are published as NuGet packages.

## Build and Test Commands

**Note:** This solution uses the modern `.slnx` (XML-based solution) format introduced in Visual Studio 2022 v17.11. Building requires the .NET 11 SDK.

### Build the solution
```bash
dotnet build NuvTools.Security.Identity.slnx
```

### Build for specific configuration
```bash
dotnet build NuvTools.Security.Identity.slnx --configuration Release
```

## Architecture and Key Components

### NuvTools.Security.Identity.Models Library

Base models and forms for ASP.NET Identity.

**UserBase\<TKey\>** - Abstract user entity extending IdentityUser\<TKey\>:
- Properties: Email (with validation), Name, Surname, Status
- NotMapped properties: Password, RefreshToken, RefreshTokenExpiryTime (runtime use only)
- Password validation: 6-40 chars, min 1 uppercase, 1 lowercase, 1 digit

**RoleBase\<TKey\>** - Abstract role entity extending IdentityRole\<TKey\>:
- Properties: Name (max 30 chars), Claims (NotMapped)

**Form Models** (all use localized validation from NuvTools.Resources):
- `LoginForm` - Email, Password
- `UserForm` - Id, Email, Name, Surname, Status, EmailConfirmed
- `UserWithPasswordForm` - Extends UserForm with Password/ConfirmPassword
- `ChangePasswordForm` - Current password, new password, confirm
- `ForgotPasswordForm` - Email
- `ResetPasswordForm` - Email, Password, Token
- `UpdateProfileForm` - Name, Surname, Email, Token

**API Models**: `TokenResponse`, `RefreshTokenRequest`

**UserRoles** - DTO for user-role associations (UserId, Roles)

### NuvTools.Security.Identity Library

Permission-based authorization system.

**AuthorizationPermissionPolicyProvider** - Custom IAuthorizationPolicyProvider:
- Dynamically generates policies for names starting with "Permission."
- Creates PermissionRequirement for matching policies
- Delegates non-permission policies to DefaultAuthorizationPolicyProvider

**PermissionRequirement** - IAuthorizationRequirement with permission string

**PermissionAuthorizationHandler** - AuthorizationHandler\<PermissionRequirement\>:
- Checks ClaimTypes.Permission claims (case-insensitive)
- Requires issuer = "LOCAL AUTHORITY"

### NuvTools.Security.Identity.AspNetCore Library

Server-side user management and role administration.

**UserServiceBase\<TUser, TRole, TKey\>** - Abstract service (all methods return IResult/IResult\<T\>):
- User CRUD: GetAllAsync, GetAsync, GetByEmailAsync, CreateAsync, UpdateAsync, DeleteAsync
- CreateWithRolesAsync - Create user and assign roles
- ToggleUserStatusAsync - Toggle Status flag
- Email confirmation: GenerateEmailConfirmationTokenAsync, GenerateEmailConfirmationUriAsync, ConfirmEmailAsync
- Email change: RequestChangeEmailUrlAsync, ChangeEmailAsync
- Password: ChangePasswordAsync, RequestResetPasswordUrlAsync, ResetPasswordAsync
- Roles: GetRolesAsync, UpdateRolesAsync

**RoleManagerExtensions** - Extension methods for RoleManager\<TRole\>:
- AddClaimsAsync, AddClaimAsync - Add claims to roles
- AddPermissionClaim, AddPermissionClaims - Add permission-type claims

### NuvTools.Security.Identity.EntityFrameworkCore Library

Identity persistence layer.

**IdentityDbContextBase\<TUser, TRole, TIdentityKey\>** - Abstract DbContext:
- Extends IdentityDbContext, implements IDbContextCommands and IDbContextWithListCommands
- Transactions: BeginTransactionAsync, CommitTransactionAsync, RollbackTransactionAsync
- Execution strategy: ExecuteWithStrategyAsync
- CRUD: AddAndSaveAsync, UpdateAndSaveAsync, RemoveAndSaveAsync
- Batch: SyncFromListAsync, AddOrUpdateFromListAsync, AddOrRemoveFromListAsync

## Architecture Patterns

### Generic Type Parameters
- `TUser` - User entity (inherits UserBase\<TKey\> or IdentityUser\<TKey\>)
- `TRole` - Role entity (inherits IdentityRole\<TKey\>)
- `TKey` - Primary key type (e.g., Guid, int) with IEquatable\<TKey\>

### Localization
All validation uses resource-based localization:
- Display attributes reference `Fields` resource type
- Validation messages reference `Messages` resources
- Error messages should use localized resources, not hardcoded strings

### Result Pattern
UserServiceBase uses IResult/IResult\<T\> wrappers from NuvTools.Common.ResultWrapper:
- `Result.Success()` / `Result<T>.Success(data)`
- `Result.Fail(message)` / `Result.ValidationFail(message)`

## Code Style and Conventions

- **Nullable reference types** are enabled (`<Nullable>enable</Nullable>`)
- **Implicit usings** are enabled (`<ImplicitUsings>enable</ImplicitUsings>`)
- **Code style enforcement** is enabled during build (`<EnforceCodeStyleInBuild>True</EnforceCodeStyleInBuild>`)
- **XML documentation generation** is required (`<GenerateDocumentationFile>True</GenerateDocumentationFile>`)

## CI and Releasing

`.github/workflows/ci.yml` builds the solution in Release with `-warnaserror` and runs the tests on every push and pull request to `main`.

Each package has its own manually-run publish workflow (`models-publish.yml`, `identity-publish.yml`, `aspnetcore-publish.yml`, `entityframeworkcore-publish.yml`), all calling the reusable `package-publish.yml`. It reads `<Version>` from the `.csproj` (never computes it), verifies the package, pushes through nuget.org trusted publishing behind the `nuget` environment, and then writes the release tag (`models-vX.Y.Z`, …). See *Releasing* in the README.

- A new package needs its own small workflow file and a row in the README table.
- The SourceLink and symbol settings (`PublishRepositoryUrl`, `EmbedUntrackedSources`, `IncludeSymbols`, `snupkg`) must be in every packable project: the workflow fails a package without its `.snupkg`.
- `NuvTools.Security.Identity.Models` is published before `NuvTools.Security.Identity.AspNetCore`, which references it as a project. When Models gains a type AspNetCore uses, its `<Version>` must be bumped and published first — the workflow only checks the dependency's version exists.
- The solution has no test project yet, so the test step passes without running anything.

## Dependencies

.NET platform packages (`Microsoft.Extensions.*`, `Microsoft.AspNetCore.*`) are referenced per target framework from that framework's own .NET line: net8.0 → 8.0.x, net9.0 → 9.0.x, net10.0 → 10.0.x, net11.0 → 11.0.x. NuvTools.* package references follow the current major (11.x) at their latest published version. See each `.csproj` for exact versions.

### NuvTools.Security.Identity.Models
- Microsoft.Extensions.Identity.Stores (per target framework)
- NuvTools.Resources
- NuvTools.Validation

### NuvTools.Security.Identity
- Microsoft.AspNetCore.Authorization (per target framework)
- NuvTools.Security

### NuvTools.Security.Identity.AspNetCore
- NuvTools.Common
- NuvTools.Security
- NuvTools.Security.Identity.Models (project reference)
- FrameworkReference: Microsoft.AspNetCore.App

### NuvTools.Security.Identity.EntityFrameworkCore
- Microsoft.AspNetCore.Identity.EntityFrameworkCore (per target framework)
- NuvTools.Data.EntityFrameworkCore
