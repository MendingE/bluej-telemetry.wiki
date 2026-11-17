# Testing and Quality Assurance

## Testing Framework

The project uses JUnit 5 for automated unit testing.

The test suite checks the behaviour of the main telemetry, event management, reporting, and export components.

**Testing Framework:** JUnit 5

<img width="442" height="182" alt="image" src="https://github.com/user-attachments/assets/d983ffd2-a977-40bd-838c-598f56228def" />

## Unit Test Coverage
The project contains 10 test classes covering the main telemetry functionality, BlueJ integration, event management, reporting, and file export.

| Test Class | Main Area Tested |
|---|---|
| ActivityTimeCalculatorTest | Active coding time calculations |
| bluejAdapterTest | BlueJ event handling and adapter functionality |
| bluejTelemetryExtensionTest | BlueJ extension lifecycle, timers, and automatic export |
| eventManagerTest | Event observer registration and notification |
| exportTest | Telemetry data export functionality |
| fileManagerTest | File management operations |
| ReportAggregatorTest | Report statistics and aggregation |
| reportStrategyPDF | PDF report generation strategy |
| storeTelemetryDataTest | Telemetry event storage |
| telemetryPuginTest | Main telemetry plugin behaviour |
<img width="340" height="305" alt="image" src="https://github.com/user-attachments/assets/5b0169a6-6cac-4988-b619-2b510e6ce14b" />

## Latest Verified Test Run

The latest testing session was conducted on November 17, 2026. The Maven build completed successfully and the JaCoCo coverage report was generated.

The previous recorded test run on November 11, 2026, reported:

- Tests run: 76
- Failures: 0
- Errors: 0
- Skipped: 0

<img width="776" height="232" alt="image" src="https://github.com/user-attachments/assets/c0a9b650-4bbc-4a86-a6ce-928225980ab6" />

## Code Coverage
The project uses JaCoCo to measure automated test coverage and identify areas of the code that are exercised by the test suite.

The latest verified JaCoCo report, generated on November 17, 2026, shows:

| Coverage Metric | Result |
|---|---:|
| Instruction Coverage | **76%** |
| Instructions Covered | 1,240 / 1,626 |
| Branch Coverage | 65% |
| Lines Missed | 89 |
| Methods Missed | 6 |
| Classes Covered | 15 / 15 |

The project achieved **76% overall instruction coverage**, exceeding the 75% target.

<img width="1375" height="502" alt="image" src="https://github.com/user-attachments/assets/03c56281-a2bf-4078-bde1-0e13eed0852f" />



## Running the Tests

From the project root directory, run:

```bash
mvn clean test