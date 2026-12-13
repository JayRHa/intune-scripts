# Group assignment report

Try the [offline explorer](https://jayrha.github.io/intune-scripts/) with sample data. For a live report, run the script from the repository root.

```powershell
./Get-AllAadGroupAssignments/Get-AllAadGroupAssignments.ps1 -AppPlatform Windows
```

Apps are labelled by Graph type, including apps with identical names. Choose All (default), Windows, macOS, iOS, Android, Web or Other. Only the app section is filtered. Unknown types appear under Other.

Add `-IncludeConditionalAccess` to request `Policy.Read.All` and report direct included and excluded group IDs and policy state. This does not evaluate nested membership, all-users rules, conditions or effective access.

Run the unmodified `.ps1` script with Microsoft Graph PowerShell. Keep its `Param()` block before executable statements; do not prepend legacy `Connect-MSGraph` / `Update-MSGraphEnvironment` calls. This script uses `Connect-MgGraph` and explicit beta request URLs.

The script requests read-only configuration, app, enrollment/service, script and group scopes. Admin consent and an Intune role with access to the policies are still required. For a stale session, run `Disconnect-MgGraph` and reconnect; inspect `(Get-MgContext).Scopes`. Global Administrator status alone does not add scopes to an existing access token. Never paste tokens into an issue.

It follows all Graph result pages, escapes group names, and rejects ambiguous duplicate names. Added coverage includes Settings Catalog / modern Endpoint Security, iOS/Android app protection, managed-device app configuration, and Windows feature/quality update profiles. Update rings are part of device configurations. Managed-app configuration is included. A group can still be in use elsewhere. A failed request terminates the report rather than falsely reporting no assignments.

Sources: [Graph groups](https://learn.microsoft.com/en-us/graph/api/group-list?view=graph-rest-1.0), [configuration policies](https://learn.microsoft.com/en-us/graph/api/intune-deviceconfigv2-devicemanagementconfigurationpolicy-list?view=graph-rest-beta), [permissions](https://learn.microsoft.com/en-us/graph/permissions-reference).

Offline tests: `pwsh -NoProfile -File tests/GroupAssignments.Tests.ps1`. These do not prove access to a real tenant.
