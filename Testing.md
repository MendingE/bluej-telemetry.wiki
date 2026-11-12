<html><body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>esting and Quality Assurance</span></h1><h2><span>Testing Framework</span></h2><p><span>The project uses JUnit 5 for automated unit testing.</span></p><p><span>The test suite checks the behaviour of the main telemetry, event management, reporting, and export components.</span></p><h2><span>Unit Test Coverage</span></h2><p><span>The test classes include:</span></p>
Test Class | Main Area Tested
-- | --
ActivityTimeCalculatorTest | Active coding time calculations
eventManagerTest | Event observer registration and notification
ExportTest | Export functionality
ReportAggregatorTest | Report statistics and aggregation
storeTelemetryDataTest | Telemetry event storage
telemetryPluginTest | Main telemetry plugin behaviour

<h2><span>Latest Verified Test Run</span></h2><p><span>During the project build on November 11, 2026, the following results were obtained:</span></p><ul data-spread="false"><li><p><span>Tests run: 23</span></p></li><li><p><span>Failures: 0</span></p></li><li><p><span>Errors: 0</span></p></li><li><p><span>Skipped: 0</span></p></li></ul><p><span>The Maven build completed successfully using JDK 21.</span></p><p><span>The project also includes JaCoCo to generate test coverage reports. The presence of the coverage tool does not by itself establish that a particular coverage percentage has been achieved.</span></p><h2><span>Running the Tests</span></h2><p><span>From the project root directory, run:</span></p><pre><code class="language-bash"><span>mvn clean test</span></code></pre><p><span>To build the packaged extension:</span></p><pre><code class="language-bash"><span>mvn clean package</span></code></pre><!--EndFragment-->
</body>
</html>