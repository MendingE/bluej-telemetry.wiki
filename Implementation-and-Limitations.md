Implementation and Limitations

----------------------------------------

Event Collection

The extension registers BlueJ listeners during startup.

The bluejAdapter handles events related to:

-Compilation

-Class changes

-Project/package activity

-Method invocation completion

The extension also polls open projects and editor information at one-second intervals.

----------------------------------------

Editor Activity and Idle Detection

----------------------------------------

Editor activity is detected by comparing the current editor text length with the previously recorded length.

When a difference is detected, an EDITOR_TYPED event is recorded.

If no detected editor change occurs for 60 seconds, an EDITOR_IDLE event is recorded.

This approach provides an estimate of editing activity. It does not capture individual keystrokes or the exact content of every edit.

----------------------------------------

Compilation Tracking

----------------------------------------

The extension records:

Compilation started

Compilation succeeded

Compilation failed

Compilation warnings

When BlueJ provides an error message and line number through its compilation event, these details are included in the recorded event.

Some compilation failure callbacks may not provide detailed error information, so a general failure message is used in those cases.

----------------------------------------

Program Execution Tracking

----------------------------------------

The extension records successful method execution and detects when a method invocation ends with an exception.

However, the BlueJ Extension API does not expose the actual exception object to the extension. Runtime exception events therefore contain a general description rather than the exact exception type, message, or stack trace.

BlueJ Terminal Output Limitation

Important API limitation: terminal output is not captured.

The BlueJ Extension API used by this project does not provide extensions with direct access to read the text displayed in the BlueJ terminal.

As a result:

The extension cannot directly retrieve terminal output.

Console messages are not stored as telemetry events.

Terminal output summaries cannot be included in the generated reports.

This is an API limitation rather than an omitted implementation step. The project records execution events where the API provides callbacks, but it cannot capture the terminal's displayed output through the available extension interfaces.

----------------------------------------

Report Generation

----------------------------------------

The JSON report contains session metadata and the recorded telemetry events.

The PDF report contains:

Total session duration

Estimated active coding time

Estimated idle time

Total compilation attempts

Compilation success rate

Compilation error breakdown

Class creation timeline

----------------------------------------

Export Behaviour

----------------------------------------

The extension provides an Export Data Now option in its Telemetry menu.

It also performs automatic exports every 10 seconds while running.

The output files are saved to the user's Desktop:

telemetry_data.json

telemetry_data.pdf

The extension also performs an export when it terminates.