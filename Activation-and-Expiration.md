# Overview

The wording and timings around when exactly a registration is **ACTIVE** and when it is **EXPIRED** can be complex, and there may also be scenarios where what the record reflects and what the actual position is differs.

This page aims to provide clarification and guidance.

Its important to understand the time notation around [midnight](https://en.wikipedia.org/wiki/Midnight). This page uses [24 hour time](https://en.wikipedia.org/wiki/24-hour_clock) notation to try and be clear. Essentially 00:00 denotes the start of the specified date. 24:00 denotes the end of the specified date. 

## Activation

For both upper and lower tier registrations we ignore the time element of when a registration is activated. So a registration that is marked active on 22 Jan 2015 at 14:35 is officially active from 00:00 22 Jan 2015.

### Lower tier

A lower tier registration is officially **ACTIVE** once the user completes the registration. It's not marked as such in the record however until the user confirms their email address at the end of the account creation step.

This does cause problems with users not realising this, and there have been occasions in the past where scripts have been run to mark lower tier records awaiting activation as active.

### Upper tier

An upper tier registration is officially **ACTIVE** once

- the registration is complete
- the balance on the registration is £0.00
- any flags added during registration have been removed via confirmation in the back office system

Users do not have to verify their email address for a registration to become active.

## Expiration

### Lower tier

Lower tier registrations never expire. Once activated they remain so until they are revoked either by the user or the Environment Agency.

### Upper tier

An upper tier registration expires 3 years from the date of activation. So a registration that is marked **ACTIVE** on 22 Jan 2015 at 14:35 is officially

- active from 00:00 22 Jan 2015
- expires at 24:00 21 Jan 2015
- is expired at 00:00 22 Jan 2015

We rely on a [background job](https://github.com/DEFRA/waste-carriers-service/wiki/Background-jobs:-expired-registrations) to actually mark registrations as expired, so because of timings of when it runs there will be periods where the record and the official state are out of sync. The following table highlights what the state is at a given time.

| Date and time     | Action                            | Data changes                              | Official state | Record state | EPR state  |
|-------------------|-----------------------------------|-------------------------------------------|----------------|--------------|------------|
| 22 Jan 2015 14:35 | Registration is marked **ACTIVE** | status = ACTIVE, expiry_date = 22/01/2018 | ACTIVE         | ACTIVE       | NOT LISTED |
| 23 Jan 2015 01:00 | EPR export run                    |                                           | ACTIVE         | ACTIVE       | NOT LISTED |
| 23 Jan 2015 06:05 | EPR import run                    |                                           | ACTIVE         | ACTIVE       | LISTED     |
| 21 Jan 2018 24:00 | Registration expires              |                                           | EXPIRED        | ACTIVE       | LISTED     |
| 22 Jan 2018 00:05 | Expired background job is run     | status = EXPIRED                          | EXPIRED        | EXPIRED      | LISTED     |
| 22 Jan 2018 01:00 | EPR export run                    |                                           | EXPIRED        | EXPIRED      | LISTED     |
| 22 Jan 2018 06:05 | EPR import run                    |                                           | EXPIRED        | EXPIRED      | NOT LISTED |

## As is and to be

The explanation set out here is not the 'as-is' situation but the 'to-be' once our work on renewals is complete (currently planned for Apr/May 2018).