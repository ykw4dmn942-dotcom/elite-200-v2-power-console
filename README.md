# Elite 200 V2 Power Console (unofficial)

A community-built Windows desktop monitor for the BLUETTI Elite 200 V2. It reads telemetry over Bluetooth LE and displays battery, power, temperature, history, and PV totals. This independent project is not affiliated with or supported by BLUETTI or the Blue-AC Console app.

## Download

Get the latest Windows executable and source archive from [Releases](https://github.com/ykw4dmn942-dotcom/elite-200-v2-power-console/releases/latest).

## Please read before installing

This is an experimental project. It has been tested with one Elite 200 V2 and one Windows PC. It may fail to connect or show inaccurate readings with other PCs, Bluetooth adapters, Windows configurations, station firmware, or BLUETTI models. Keep the official BLUETTI app available and verify readings on the station itself. Do not rely on this monitor for safety-critical decisions.

The release targets 64-bit Windows 10 (version 2004/build 19041 or later). Bluetooth LE support and Microsoft Edge WebView2 Runtime are required. Windows will show a User Account Control prompt because the app requests administrator access. Close Blue-AC Console on your iPhone while this monitor connects; the station accepts one Bluetooth connection at a time.

## Data and privacy

History, PV totals, appearance preferences, and the last station selection are saved locally under %LOCALAPPDATA%\Elite200V2PowerConsole. The app is designed not to send station telemetry to a cloud service. Avoid sharing local history or diagnostic files publicly.

## Build from source

Download the source archive from Releases. On Windows, install the .NET 10 SDK and run src/native-dotnet/Build Windows Release.bat. End users do not need Python or the .NET SDK to run the release executable. WebView2 Runtime is still required.

The source is licensed under [MIT](LICENSE).
