# Utdanning Lærling Adapter

This adapter gathers apprentice data from VIGO and posts it to FINT.

It reads active contracts from VIGO's `laktiv` endpoint and publishes three FINT resources under `utdanning/larling`.

- `larling` contains the contract type and apprenticeship period, with links to the person, training company and programme area.
- `person` represents the apprentice.
- `virksomhet` represents the training company.

## Build and test

Use JDK 17 and the included Gradle wrapper. The integration tests use WireMock and test credentials, so you can run them without access to live VIGO or FINT services.

```sh
./gradlew test bootJar
```

Gradle writes the executable JAR to `build/libs/` and the test report to `build/reports/tests/test/index.html`.

## Run the adapter

**Check the destination before starting.** Each publisher schedules a full sync one second after startup. The default destination is `https://beta.felleskomponent.no` for `fintlabs.no`. Verify `fint.adapter.base-url`, `fint.adapter.org-id` and `fint.adapter.id` in [application-adapter.yml](src/main/resources/application-adapter.yml) or override them for your environment.

Supply these Spring properties through your runtime configuration. Keep credentials out of version control.

| Property | Value |
| --- | --- |
| `fint.fylkesnr` | County number sent to VIGO in the `fylkesnr` header |
| `fint.api-key` | VIGO API key |
| `fint.core.oauth2.client-id` | FINT OAuth client ID |
| `fint.core.oauth2.client-secret` | FINT OAuth client secret |
| `fint.core.oauth2.username` | FINT adapter username |
| `fint.core.oauth2.password` | FINT adapter password |

Spring loads the [adapter](src/main/resources/application-adapter.yml) and [OAuth](src/main/resources/application-oauth.yml) profiles automatically. Once configured, start the adapter with the Gradle wrapper.

```sh
./gradlew bootRun
```

## Sync schedule

After the initial sync, all three publishers run a full sync daily at 01:00 in the scheduler's time zone. Override `fint.cron` to change the default Spring cron expression (`0 0 1 * * *`). Setting it to `"-"` disables recurring syncs only. The startup sync still runs.
