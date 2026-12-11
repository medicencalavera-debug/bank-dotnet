# Windows .NET: Account opening check

Here is a Windows .NET project in C# that handles this case. Adds a face match and liveness step to a bank account opening flow.

Runs after the document upload. The compliance team gets the score and the liveness verdict.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

Keep the engine files next to the built executable, or the service can't find them.

Fixes and questions are welcome. Open an issue if something breaks.
