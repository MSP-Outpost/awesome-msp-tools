# December 2026 MSP vendor changes

December 2026 snapshot, checked December 3. Use the three checks below to find client systems that need a change before the deadline. For later reviews, confirm current dates and terms with the vendor.

## December 9 · 3CX retires its legacy mail server

- **Check the hosting model, PBX version and outbound email setting.** Self-managed V18 or V20 Update 8 and earlier are affected if they still use the legacy 3CX mail server. Those systems will lose email delivery for voicemail, missed calls, welcome messages and system alerts. V20 Update 9 and later, Hosted by 3CX, 3CX SMB and systems already using their own mail service are outside this retirement. [3CX retirement notice](https://www.3cx.com/blog/news/legacy-mail-server-retirement/) · [Vendor Watch entry](https://mspoutpost.com/vendor-watch#vw-bd9d2d8a-ca7d-4492-8e78-bd6f92cd9184)
- **Make the mail change before December 9.** Have the voice engineer schedule an upgrade to V20 Update 10 or move the PBX to a client-approved mail service. After the change, send a test message and leave a test voicemail. Record actual delivery in the intended mailbox.

## December 31 · BeyondTrust ends support for perpetual licenses

- **Check the license on the order or entitlement record.** The deadline applies to perpetual licenses across BeyondTrust products, including Remote Support and Privileged Remote Access. On-premises and SaaS subscriptions are outside this licensing change and follow their own support terms. [BeyondTrust licensing FAQ](https://assets.beyondtrust.com/assets/documents/BeyondTrust-Perpetual-Licensing-EOS-EOL-FAQ.pdf) · [Vendor Watch entry](https://mspoutpost.com/vendor-watch#vw-cb15c992-8098-42f1-b2fb-e6b17122b590)
- **Confirm how support will continue.** Ask the account owner to confirm coverage and available subscription options with BeyondTrust or the reseller. Get the client's decision and effective date in writing. If the license transition changes the remote support workflow, verify a representative helpdesk session and any ticket integration before closing the change.

## December 31 · SUSE Linux Enterprise Server 15 SP4 reaches the end of LTSS

- **Check the edition, service pack and entitlement.** SUSE lists December 31, 2026 as the end of Long Term Service Pack Support (LTSS) for base SLES 15 SP4. General support for that service pack ended December 31, 2023. Other service packs, editions and modules have their own lifecycle entries. [SUSE Product Support Lifecycle](https://www.suse.com/lifecycle/) · [Vendor Watch entry](https://mspoutpost.com/vendor-watch#vw-57089e54-5087-41b8-8424-a4f466b9b398)
- **Agree on a supported target and change window.** Have the Linux engineer confirm the supported migration path and the application owner's compatibility requirements. Confirm a usable backup and rollback plan, then validate the application after migration. If the change will miss the deadline, record the support gap and get a dated decision from the client.

## Worked example · A December change review

In this fictional example, an MSP reviews Harbor Fabrication's inventory on December 3. The dates in the decision column are internal targets.

| Asset and evidence at review | Decision and owner | Evidence to attach to the ticket |
| --- | --- | --- |
| Branch PBX. Admin console shows self-managed V20 Update 8 and 3CX mail. | **Change before the deadline.** Voice engineer switches to the client's SMTP service on December 7. | Approved change, updated mail mode and delivery timestamps for test email and voicemail. |
| Helpdesk remote support appliance. Latest order records an on-premises BeyondTrust Remote Support subscription. | **Outside scope.** Account manager records the subscription and keeps the existing renewal reminder. | Order reference and renewal date. |
| Privileged Remote Access appliance. Purchase order shows a perpetual license. | **Confirm ongoing coverage.** Account manager asks for an on-premises subscription quote and takes it to the client for a December 11 decision. | Written coverage terms, approval and confirmed subscription start date. |
| Inventory application VM. Host reports SLES 15 SP4 and entitlement record shows LTSS. | **Plan the migration.** Linux engineer confirms the path and target with the application owner. The client approves a December 18 window after staging validation. | Version and entitlement records, application sign-off, rollback plan, and post-change OS and application checks. |

If the version, mail route or entitlement is missing, assign someone to verify it and set a due date. Keep that asset open in the review until the evidence supports a decision.
