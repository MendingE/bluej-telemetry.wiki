# Testing and Quality Assurance

## Testing Framework

The project uses JUnit 5 for automated unit testing.

The test suite checks the behaviour of the main telemetry, event management, reporting, and export components.

## Unit Test Coverage

The test classes include:

| Test Class | Main Area Tested |
|---|---|
| ActivityTimeCalculatorTest | Active coding time calculations |
| eventManagerTest | Event observer registration and notification |
| ExportTest | Export functionality |
| ReportAggregatorTest | Report statistics and aggregation |
| storeTelemetryDataTest | Telemetry event storage |
| telemetryPluginTest | Main telemetry plugin behaviour |

## Latest Verified Test Run

During the project build on November 11, 2026, the following results were obtained:

- Tests run: 23
- Failures: 0
- Errors: 0
- Skipped: 0

The Maven build completed successfully using JDK 21.

The project also includes JaCoCo to generate test coverage reports. The presence of the coverage tool does not by itself establish that a particular coverage percentage has been achieved.

## Running the Tests

From the project root directory, run:

```bash
mvn clean test