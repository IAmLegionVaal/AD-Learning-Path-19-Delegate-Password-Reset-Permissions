# AD Learning Path 19 — Delegate Password Reset Permissions

## Objective
Delegate password reset, unlock, and forced-password-change rights over the lab Users OU without granting broad domain administration rights.

## Prerequisites
- Dedicated helpdesk security group
- Test user OU
- Non-privileged helpdesk test account
- RSAT and AD Users and Computers

## Setup
1. Create `GG-Helpdesk-Password-Reset` and add only designated lab operators.
2. In ADUC, run the Delegation of Control Wizard on `OU=Users`.
3. Select the task for resetting user passwords and forcing change at next sign-in.
4. Export and review the resulting OU ACL.
5. Test permitted reset/unlock tasks and confirm unrelated administration remains unavailable.

```powershell
$DomainDN = (Get-ADDomain).DistinguishedName
New-ADGroup -Name 'GG-Helpdesk-Password-Reset' -GroupScope Global `
    -GroupCategory Security -Path "OU=Groups,$DomainDN" `
    -Description 'Lab password reset operators'

dsacls.exe "OU=Users,$DomainDN"
```

## Validation
Run the following while signed in with the delegated lab operator:
```powershell
Set-ADAccountPassword -Identity ajohnson -Reset `
    -NewPassword (Read-Host 'New temporary password' -AsSecureString)
Unlock-ADAccount -Identity ajohnson
Set-ADUser ajohnson -ChangePasswordAtLogon $true
```
Also test an unrelated change outside the delegated scope and record the expected denial.

## Evidence
Store delegation screenshots, OU ACL output, permitted reset/unlock tests, denied unrelated action, group membership, review owner, errors/remediation, and final result under `evidence/`.

## Troubleshooting
- Permission not active: refresh the operator token and verify the target OU.
- Inheritance confusion: inspect object-specific and inherited entries.
- Scope too broad: remove the broad entry and delegate the exact task again.

## Security notes
Password reset can transfer control of an account. Keep privileged identities outside the delegated OU, monitor use, and review membership regularly.

## Cleanup
Remove the test operator from the group and remove test delegation only through a documented ACL change.

## References
- Microsoft Learn: Delegate control in Active Directory
- Microsoft Learn: `Set-ADAccountPassword`

## Next activity
`AD-Learning-Path-20-Delegate-OU-Administration`
