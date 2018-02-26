# Overview

A waste carrier registration can have one of 5 statuses

- ACTIVE
- EXPIRED
- INACTIVE
- PENDING
- REFUSED
- REVOKED

This is held in the `metaData.status` field of a registration.

## ACTIVE

A lower tier registration is `ACTIVE` once the user has confirmed their email address. Until then it remains as `PENDING` and not visible on the public register.

An upper tier registration is `ACTIVE` once it has been paid for, and any match flags have been approved. Users are **not** required to confirm their email address for the registration to become `ACTIVE`.

## EXPIRED

Lower tier registrations never expire so no lower tier registration should have this status.

Upper tier registrations [expire after 3 years](https://github.com/DEFRA/waste-carriers-renewals/wiki/Activation-and-Expiration#expiration) from date of activation. How this is done is via a [job](https://github.com/DEFRA/waste-carriers-service/wiki/Background-jobs:-expired-registrations) that runs nightly in the Java services looking for expired registrations. Any it finds it marks as `EXPIRED`.

## INACTIVE

A registration is marked as `INACTIVE` when the **De-register** option is used by the user (when signed in) or by NCCC in the back office. Both upper and lower tier registrations can be de-registered and once done, cannot be marked as anything else.

## PENDING

A registration is `PENDING` whilst it is awaiting further actions to be completed to process the registration, and whilst no other actions have been taken. So a lower tier registration will remain as `PENDING` until the email is confirmed. An upper tier will remain as `PENDING` until it is paid, and if flagged approved.

## REFUSED

Only `ACTIVE` upper tier registrations which have been flagged by the matching service can be refused. When refused, users are required to provide a reason why the registration is being marked as `REFUSED`, which is captured in `metaData.revokedReason`.

Once `REFUSED` a registration can still be **Approved**. Again a reason must be given and this overrides the message in `metaData.revokedReason`. The registration will then be marked as `PENDING` if payment is outstanding, or `ACTIVE`.

## REVOKED

Only `ACTIVE` upper tier registrations can be revoked. When selected, users are required to provide a reason why the registration is being marked as `REVOKED`, which is captured in `metaData.revokedReason`.

The registration can still be **De-registered** (see `INACTIVE`). It can also be 'Un-revoked'. Again a reason must be given and this overrides the message in `metaData.revokedReason`.
