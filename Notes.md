Focus/ selling point tegenover SonarQube: laagdrempelig, easy to configure, user-friendly.

CodeMetrix bekijken om complexiteitscore na te kijken. Regels baseren op literatuur?

Kijken wat de trigger is (wanneer wordt de analyse uitgevoerd).

Voor frontend -> React (iets gekend) want analyzer aspect is al veel nieuw.
	-> Frontend is niet de focus van het project.

### Idee: Nuget als plugin systeem
feedback: misschien moeilijk zelf regels te schrijven zonder NuGet formaat te gebruiken, misschien moeilijk regel-per-regel instellen ipv hele NuGet packages aan/uit zetten.
mogelijke oplossing: NuGet wrapper die Analyzer package verbindt met onze eigen API

### CHECK
Template generated code gebruikt .NET Framework 4.8 -> Frozen sinds 2019 -> Hervormen naar .NET 7?

### plugin systeem requirements
- rules aan/ uit zetten (per repo of globaal?) -> config file?
- severity instellen?
- 