<html><body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Requirements and Scope</span></h1><h2><span>Project Objective</span></h2><p><span>The objective of BlueJ Telemetry is to provide insight into student programming activity by collecting events generated during the use of the BlueJ IDE.</span></p><p><span>The collected information can be used to examine coding activity, compilation behaviour, and development progress.</span></p><h2><span>Implemented Functionality</span></h2>
Requirement | Implementation
-- | --
Project activity | Records project opening, closing, creation/opening detection, and disappearance from the open-project list
Class activity | Records class creation, modification, renaming, and deletion
Editor activity | Detects changes in editor text length
Idle detection | Records inactivity after 60 seconds without a detected editor change
Compilation tracking | Records compilation starts, successes, failures, and warnings
Program execution | Records successful method execution and runtime exception events
JSON export | Exports session metadata and recorded events
PDF reporting | Generates a summary of session duration, activity time, compilation results, and class creation
Session tracking | Records session start and end events

<h2><span>Output</span></h2><p><span>The extension generates two report files:</span></p><ul data-spread="false"><li><p><code dir="ltr"><span>telemetry_data.json</span></code></p></li><li><p><code dir="ltr"><span>telemetry_data.pdf</span></code></p></li></ul><p><span>Both files are exported to the user's Desktop.</span></p><h2><span>Scope and Limitations</span></h2><p><span>The implementation is limited by the information exposed through the BlueJ Extension API.</span></p><p><span>In particular, the extension cannot directly retrieve the text displayed in the BlueJ terminal. Consequently, terminal output is not captured or included in the reports.</span></p><p><span>Runtime exceptions are detected through BlueJ's invocation-finished events, but the API does not expose the exception object to the extension. The system therefore records a general runtime exception message rather than the exact exception details.</span></p><p><span>Editor activity is detected by periodically checking editor text length. This provides an indication of editing activity, rather than a complete record of every keystroke or edit operation.</span></p><!--EndFragment-->
</body>
</html>