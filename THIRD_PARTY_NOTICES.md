# Third-Party Notices

Site Action Trace includes third-party libraries and standard
ASP.NET Core project template components.

## Included Components

| Component | Version | License | License File |
|---|---|---|---|
| Bootstrap | 5.3.3 | MIT | wwwroot/lib/bootstrap/LICENSE |
| Popper | 2.11.8 | MIT | wwwroot/lib/bootstrap/LICENSE-POPPER.txt |
| jQuery | 3.7.1 | MIT | wwwroot/lib/jquery/LICENSE.txt |
| jQuery Validation | 1.21.0 | MIT | wwwroot/lib/jquery-validation/LICENSE.md |
| jQuery Unobtrusive Validation | 4.0.0 | MIT | wwwroot/lib/jquery-validation-unobtrusive/LICENSE.txt |
| ASP.NET Core project template | .NET 10 reference | MIT | LICENSES/ASP.NET-Core-MIT.txt |

## Upstream Sources

- Bootstrap: https://github.com/twbs/bootstrap
- Popper: https://www.npmjs.com/package/@popperjs/core/v/2.11.8
- jQuery: https://github.com/jquery/jquery
- jQuery Validation: https://github.com/jquery-validation/jquery-validation
- jQuery Unobtrusive Validation: https://github.com/aspnet/jquery-validation-unobtrusive
- ASP.NET Core: https://github.com/dotnet/aspnetcore

Popper is included within the Bootstrap JavaScript bundle.

The jQuery Unobtrusive Validation 4.0.0 upstream license file
specifies MIT, although its JavaScript header references Apache 2.0.
The original upstream license file and header are retained.

The ASP.NET Core project template contains standard scaffolded
components. The .NET 10.0.0 upstream template was used as a
reference for identifying retained template code.

## NuGet Dependencies

The following direct NuGet dependencies are restored during
development, building, and testing:

- Microsoft.EntityFrameworkCore.Sqlite 10.0.15
- Microsoft.EntityFrameworkCore.Tools 10.0.15
- Microsoft.NET.Test.Sdk 17.14.1
- coverlet.collector 6.0.4
- xunit 2.9.3
- xunit.runner.visualstudio 3.1.4

These packages and their transitive dependencies are restored
separately through NuGet. Compiled package binaries and runtime
libraries are not included in the source distribution.

## Distribution

This repository is distributed as source code for educational
and professional portfolio purposes.

Third-party components remain subject to their respective
licenses. Their inclusion does not apply those licenses to
the independently developed application code.