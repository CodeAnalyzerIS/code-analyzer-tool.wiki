## Enabled/ Disabled afdwingen in RuleLoader ipv .editorconfig or AdditionalText  !IMPORTANT!

research autofac voor automatisch injecteren van externe plugins

research temporal table for backend and IOptinos or ICOnfiguration for config

Focus/ selling point tegenover SonarQube: laagdrempelig, easy to configure, user-friendly.

Nuget als plugin systeem => not possible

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

### Roslyn analysis uncouplen:

- moeilijk om interface te schrijven die op gelijkaardige manier werkt met initialze() en RegisterSyntaxNodeAction
	- betekent ook dat custom non-roslyn rules een eigen compiler zouden nodig hebben om gelijkaardige functionaliteit te hebben (analyzers opgeroepen wanneer node gedetect wordt)
	- eenvoudige oplossing: alle analyzers werken onafhankelijk en worden niet samen in 1 compilation uitgevoerd 
		- Nadeel: INEFFICIENT
	- Alternatieve oplossing: interface voor Analyzers die globaal iets analyzeren (maakt ook analyzers mogelijk die niet per see code analyzeren) dus heel de roslyn analyzer met de verschillende analyzers zou dan gebundeld zijn in 1 analyzer/ plugin
        - Main moet resultaat alle analyzers bundelen en doorsturen naar backend
             - Er moet dus een type zijn voor de results (a la Microsoft.CodeAnalysis.Diagnostic met ook type voor Location, Severity, enz.)
             - Regels en config ervan aan analyzer bundels toevoegen moet makkelijk blijven 

### Plugin syteem idee alternatief?
- reflection?
- Dependency injection??????
- nuget package????