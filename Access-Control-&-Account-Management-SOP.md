Access Control Policies
=======================

Shared/Group Accounts & Credential Sharing
------------------------------------------

Shared accounts and credential sharing are **strictly** prohibited.

---

Account Management Processes
============================

Account manager selection and approval
--------------------------------------

1. TTA Smart Hub Product Owner and TTA Smart Hub Government Technical Monitor will initially fulfill the role of account managers.
1. Account manager duties may be delegated to each Region via the TTA Coordinator and/or Regional TTA contract CORs.

Note: If the system ever needs to be recreated from scratch, the first admin account to be created is controlled by [this bootstrap script](https://github.com/HHS/Head-Start-TTADP/blob/main/src/tools/bootstrapAdminCLI.js). A new PR should be opened to [update the `ADMIN_USERNAME`](https://github.com/HHS/Head-Start-TTADP/blob/main/src/tools/bootstrapAdmin.js#L7) if it is ever needed again.

Account request, approval, and creation
---------------------------------------

![account creation workflow diagram](http://www.plantuml.com/plantuml/png/dP91JyCm38Nl_HNcjlq5Tc0W8OtpDkvMwgtMqcJ4piR-FKcAKPd4XLkL-dtlvSLhKKoQHzyzd1CUHuGiz4v9sQ5_Eq0CNPle7lT22Nmy2d202oDijg_RLSS7MBHV0qex0dGkvg1FIz210Ynk9CiEO0AmGAAU4pcb7ZJ2RlUysR_0bNMeIX8ffoSAgo8nTbNvw4xKtqCDEsPH40fzeNza4fsXuvaIQamL33bKa6LSDOHeF9SFyaBpsvY-o4SMuHW4XFJF27YhzTHsiEIuC5qXaOkfbohWz0k4tiVhP5zIVxl38iG9QJaiAD0dYygFjysPkOrn8MUD8xRtypTmYL2fhqxcKNERCH_-K-A05xglfJWOS2fqTg4vtz2Mk0KiaBO17AQjCiQw4FFelm00)

1. User account must first be created in Head Start Enterprise System (HSES)
1. User logs into TTA Smart Hub via HSES to automatically submit a request for TTA Smart Hub access
1. A User Profile with no access permissions is automatically created the first time a user logs in via HSES. The user will not be able to view anything until permissions are assigned to their User Profile.
1. Users will submit a Smartsheet form to request access permissions being added to their account. TTA Smart Hub Account Managers will review these requests, compare these users to Regional Staffing Rosters, and assign TTA Smart Hub role-based access permissions as appropriate to their jobs as defined in the Staffing Rosters.

![permissions setting workflow diagram](http://www.plantuml.com/plantuml/png/ZP11JWCn34NtESNVCRt2T44hRa3R0qIfPuZ8s60x86wF9niaLjrOzlzVxqi-cMVrlhKqbZIVIv7EZYrpNacXz5Nfsz0jZW_IhPfLuT0_EvaVKrqmtNQp6ZAkrpDUX5rpST7d0_oD6DCFsI41yuNyFycGerBlbLUu3FV9eD88esQDJ6wuU5wMFVCgvgJ7HCq84yk3t4Bi6XpHFwO4iT3e2XxVwvBc6pSfxmCsj7IA4V_v1G00)

Account review (frequency and process)
--------------------------------------

![account disablement workflow diagram](http://www.plantuml.com/plantuml/png/XOynQeP048NxFSKhjKkQ49BYzm2f0XvWq56NpEx8pgxYxRCA5e64DCFmU7mVhxDCAPSWxdfSufKfu-sJDyyxYd423OEMcD-Tdz3qPo9a6QBpp2DyHD34o0j5FBy-OQJ3GBC-sffnH7EmjQuIWsuC4i7AANWphz4m9GteVsXOZFzNlVnf-j3XwnSacgYjupZwwPwvBrvgVaBlhY4hqhN-SRLTLqy9yWq0)

1. PO or GTM will review accounts with permissions on a monthly basis.
1. Users who have been removed from Staffing Rosters will have access permissions revoked.

Account disablement, triggers, and process
------------------------------------------

1. HSES account disablement automatically cascades to TTA Smart Hub, because a user that cannot log into HSES also cannot use HSES to log into TTA Smart Hub.
1. TTA Smart Hub Account Managers will review accounts every 60 days and disable access permission by removing the `SITE_ACCESS` permission for accounts that have not been active in that time.
1. Users who have not logged in in the past 60 days will appear in the `Show users to lock` admin filter.

Account termination, triggers and process
-----------------------------------------

1. HSES account termination automatically cascades to TTA Smart Hub, because a user that cannot log into HSES also cannot use HSES to log into TTA Smart Hub.
1. TTA Smart Hub Account Managers will review accounts every 180 days and revoke all permissions from accounts that have not been active in that time.
1. Users who have not logged in in the past 180 days will appear in the `Show users to disable` admin filter.

Cloud.gov Access
================

Any vendor developer who has passed their security clearance can be granted "Developer" access to any space. Access to the `ttahub-prod` space should still be limited to those users who should be able to access Production under the limited circumstances laid out in the [Production Data Access policy](https://github.com/HHS/Head-Start-TTADP/wiki/TTAHUB-System-Operations#production-data-access). Instead, those developers should be granted "Auditor" access to enable them to access the Kibana logs at https://logs.fr.cloud.gov/
