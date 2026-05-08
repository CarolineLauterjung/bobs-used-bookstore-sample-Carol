# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The solution build output contains no errors across all five projects:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

This indicates the transformation to cross-platform .NET has completed without introducing any build-time errors. The following steps outline how to validate, test, and deploy the solution.

---

## 1. Restore and Build the Solution

Run a clean restore and build from the solution root to confirm the error-free state is reproducible in your local environment:

```bash
dotnet restore
dotnet build --configuration Release
```

Verify that no warnings are promoted to errors and that all projects compile successfully.

---

## 2. Run the Unit Tests

Execute the test project to confirm that existing test coverage passes under the new runtime:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the output for:
- Any failing tests that may indicate behavioral differences between the legacy .NET Framework runtime and the new cross-platform .NET runtime.
- Any skipped tests that may need to be re-enabled or rewritten.

---

## 3. Verify Runtime Behavior of the Web Project

Start the web application locally and confirm it runs as expected:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Check the following:
- The application starts without runtime exceptions.
- All routes and pages load correctly.
- Any authentication or session handling behaves as expected.
- Static assets are served correctly.

---

## 4. Validate the Data Layer

Since `Bookstore.Data` handles persistence, confirm the following:

- **Database connectivity**: Ensure connection strings in `appsettings.json` (or equivalent) are updated for the target environment.
- **Migrations**: If Entity Framework Core is used, verify that existing migrations are compatible and apply cleanly:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

- **Data access behavior**: Manually or programmatically test key read and write operations to confirm data integrity.

---

## 5. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Confirm the following:

- All CDK construct dependencies are compatible with the version of the AWS CDK SDK referenced in the new project file.
- Synthesize the CDK stack to check for any infrastructure definition errors:

```bash
dotnet run --project app/Bookstore.Cdk/Bookstore.Cdk.csproj
```

Or, if using the CDK CLI:

```bash
cdk synth
```

---

## 6. Check for Removed or Changed APIs

Cross-platform .NET does not include certain APIs that were available in .NET Framework. Even without build errors, runtime issues can occur. Review the following areas manually:

- Any use of `System.Web` namespaces, which are not available in cross-platform .NET.
- `ConfigurationManager` usage, which should be replaced with `Microsoft.Extensions.Configuration`.
- Any P/Invoke or Windows-specific API calls that may fail on non-Windows platforms.
- Third-party NuGet packages that may have been updated to newer major versions with breaking changes.

You can use the [.NET Upgrade Assistant compatibility analyzer](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview) or the `Microsoft.DotNet.ApiCompat` tooling to assist with this review.

---

## 7. Test Against the Target Environment

Before final deployment, run the application against an environment that mirrors production:

- Use the same operating system as the production target if cross-platform compatibility is a concern.
- Confirm environment-specific configuration (e.g., environment variables, secrets management) is correctly configured.
- Exercise all major application workflows to surface any runtime-only issues not caught by unit tests.

---

## 8. Publish the Application

Once validation is complete, publish the application:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Review the contents of the `./publish` directory to confirm all required files, including configuration files and static assets, are present before deploying to the target environment.