# NTN Sales Order Fulfillment: JDE to Salesforce Sync

A MuleSoft (Mule 4) application that copies sales order fulfillment lines from JD Edwards (Oracle database) into the Salesforce `Sales_Order_Fulfillment__c` object. It runs on a schedule, every 30 minutes, and has no inbound API.

## How it works

1. **Schedule.** `sales_order_flow` starts every 30 minutes.
2. **Watermark.** The current time (America/New_York) is converted to a JDE Julian date (`CYYDDD`) and time (`HHmmss`). The previous run's value is read from the object store. On the first run, the current value is used.
3. **Extract.** The SQL script for the environment (`queryScript/sqlScript-salesOrder-<env>.dwl`) is run against JDE.
4. **Transform.** `dwl/salesOrderDetails.dwl` maps JDE columns to Salesforce fields.
5. **Filter.** Only records with a `StandardOrder__c` value are kept.
6. **Upsert.** For each record:
   - Find an existing `Sales_Order_Fulfillment__c` by `Line__c`.
   - Look up the related `Account` (by `JDE_AddressNumber__c`) and `Order` (by `OrderNumber`) with a composite request.
   - Create the record (`POST`) or update it (`PATCH`) with a second composite request.
7. **Save watermark.** The current run time is stored for the next run.

### Source data

Only rows matching all of these are selected:

| Filter | Value |
| --- | --- |
| Branch/plant (`SDMCU`) | `1801` |
| Company (`SDKCOO`) | `00010` |
| Reference (`SDVR02`) | contains `SA-` |
| Ship-to (`SDSHAN`) | `30256`, `30257` |
| Updated date and time (`SDUPMJ`, `SDTDAY`) | relative to the watermark (see [Known issues](#known-issues)) |

Tables read: `F4211` (sales order detail), `F0101` (address book), `F4780`, `F4104` (item cross-reference), `F0005` (user defined codes), `F4101` (item master) and `F4102` (item branch).

| Environment | Data schema | Control schema |
| --- | --- | --- |
| `dev` | `TESTDTA` | `TESTCTL` |
| `uat` | `CRPDTA` | `CRPCTL` |
| `prod` | `PRODDTA` | `PRODCTL` |

`Line__c` is the match key. It is built from the Salesforce order number in `SDVR02` (the first 8 characters after `SA-`), the JDE order number and the line number: `<order>:(<JDE order>-<line>)`.

On update, `Line__c` and `StandardOrder__c` are not sent, so they keep the values set at creation.

## Project structure

```text
src/main/mule/
  salesorderfulfilllmentMain.xml      Scheduled main flow and watermark
  implementation/
    salesorderfulfillmenImplFlow.xml  JDE query, transform and Salesforce upsert
  globalConfiguration.xml             Connectors and property loading
  globalErrorHandler.xml              Default error handler and alert email
src/main/resources/
  dwl/                                DataWeave transforms
  queryScript/                        SQL per environment (dev, uat, prod)
  properties/                         Configuration per environment
  log4j2.xml                          Logging
src/test/munit/                       MUnit test suites
src/test/resources/                   Mock data for tests
```

## Prerequisites

- Java 17
- Mule Enterprise runtime 4.9.1 (the minimum is 4.9.0)
- Maven, or Anypoint Studio
- Access to the MuleSoft Maven repositories listed in `pom.xml`, with credentials in your Maven `settings.xml`
- Network access to the JDE Oracle database, Salesforce and Microsoft Graph
- A Salesforce connected app that allows the OAuth client credentials flow
- A Microsoft Entra ID app registration that can send mail through Microsoft Graph
- The encryption key for the secure properties files

## Configuration

Two runtime properties are required:

| Property | Purpose |
| --- | --- |
| `mule.env` | Environment: `dev`, `uat` or `prod` |
| `encrypt.key` | Key that decrypts the secure properties (Blowfish) |

The application loads these files from `src/main/resources/properties/`:

- `common.yaml`: retry and timeout settings
- `<env>-properties.yaml`: hosts, endpoints and other non-secret values
- `<env>-secure-properties.yaml`: passwords, client IDs and secrets

Values in the secure files are encrypted and written as `"![...]"`. Encrypt new values with MuleSoft's Secure Properties Tool, using the Blowfish algorithm in CBC mode and the same key. Never commit the key or a plain-text secret.

Settings that each environment needs:

| Key | File | Used for |
| --- | --- | --- |
| `database.host`, `database.port`, `database.serviceName` | properties | JDE connection |
| `database.userName`, `database.password` | secure | JDE credentials |
| `sf.tokenEndpoint` | properties | Salesforce OAuth token URL |
| `sf.oauth.consumerKey`, `sf.oauth.consumerSecret` | secure | Salesforce OAuth client |
| `outlook.BaseURL`, `outlook.tokenURL`, `outlook.scopes`, `outlook.user` | properties | Alert email through Microsoft Graph |
| `outlook.client_id`, `outlook.client_secret` | secure | Microsoft Graph OAuth client |
| `smtp.host`, `smtp.port`, `smtp.user`, `smtp.to` | properties | SMTP settings; `smtp.to` is the comma-separated alert recipient list |
| `smtp.password` | secure | SMTP password |
| `objectstore.maxEntry`, `objectstore.ttl`, `objectstore.expInterval` | properties | Outlook token store |

> **Note:** currently only `prod` defines the `sf.*` keys and `smtp.to`. See [Known issues](#known-issues).

## Build, run and test

Build the deployable package without running tests:

```powershell
mvn clean package -DskipTests
```

Run the MUnit tests and produce an HTML coverage report:

```powershell
mvn clean test "-Dmule.env=prod" "-Dencrypt.key=<key>"
```

To run locally in Anypoint Studio, import the project and add these VM arguments to the run configuration:

```text
-M-Dmule.env=<env> -M-Dencrypt.key=<key>
```

Running locally connects to the real systems of the chosen environment and writes to Salesforce.

When you deploy (CloudHub or on-premises), set `mule.env` and `encrypt.key` as runtime properties, and protect `encrypt.key`.

## Error handling and logging

- Database queries are retried, using the `retry.*` settings in `common.yaml`.
- For connectivity and retry-exhausted errors, the global error handler sends an email with the subject "Connectivity Issue" through Outlook 365.
- Other errors are logged.
- Errors while processing records in Salesforce are caught and logged inside `compositeRequestFlow`. They do not send an email.

Logs are written to `$MULE_HOME/logs/salesorderfulfilllment.log`, rotating at 10 MB with 10 files kept. Record payloads are logged at `INFO` level.

## Known issues

These come from reading the code and have not been reproduced at runtime.

- **`dev` and `uat` Salesforce settings.** The connectors read `sf.tokenEndpoint` and `sf.oauth.*`. The `dev` and `uat` files still use `salesforce.*` keys, so the application is not expected to start in those environments.
- **Alert recipients.** `smtp.to` is defined only for `prod`.
- **Records missed across days (`prod`).** The query requires both `SDUPMJ >= last date` and `SDTDAY >= last time`. A row updated on a later day, at a time of day earlier than the last run's time, is skipped.
- **Different time filters.** `dev` and `uat` use `SDTDAY < last time`, while `prod` uses `>=`. `dev` also compares the date with the current run instead of the previous one.
- **Failed records are not retried.** One error inside the record loop stops the remaining records, and the watermark still advances.
- **Limited tests.** The main MUnit test only checks that the payload is not null.
