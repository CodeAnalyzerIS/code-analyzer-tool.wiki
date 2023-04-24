## Code Analyzer:
* Roslyn (.NET Compiler API)
* Niet strikt couplen aan Roslyn (andere use cases?)
* Hoeveelheid regels?
    * Architectuur moet bewezen worden: 3a4 moeilijke regels!!!
    * Heel wat makkelijke regels => mooi voor de demo (zoveel als mogelijk indien de tijd het toe laat)
			* Voor de demo => duidelijk maken waarom iets moeilijk is.
    * Configurabiliteit van de regels (severity, parameters vd regel (max aantal ctor parameters))
    * Model vd applicatie
        * Een klant zet zelf de code analyzer op (Info Support)
	* Binnen zo'n instantie zijn er "projecten"
	* Iedereen zou er wel aan kunnen technisch gezien...
    * Deployment / architectuur vd applicatie
        * Service: API-layer
	* Service: frontend-layer
	* Misschien Swagger?
    * Trigger
	* Webhooks: geen ondersteuning voor private! Deal breaker...
	* CI/CD (eerst kijken naar Github):
		* Custom Github action ??? -> Tool kan sowieso draaien.
		* Analyse gebeurd lokaal in de CI context
		* De tool moet ook "gerunt" kunnen worden
			* Docker     ?
			* Executable ?
		* Tool runt:
			* Solutions inladen
			* Document inladen
			* Diagnostics
			* Tool met een POST sturen naar API endpoint van de service
			* API endpoint -> wordt ingeladen via configuratie.
    * Configuratie
	* Direct via de tool in de pipeline
	* Config bestand in de root (JSON)
	* API endpoint
	* Over welk project het gaat.
    * Credentials van de tool zelf
        * Hoe maak ik een project initieel?
	* Initiele push -> nieuw project aanmaken.
	* Authenticatie als er tijd is!!!
    * Plugins
	* Willen we wel hebben...
	* Hoe gaan we die inladen ???
	* Een folder: config met plugins.
    * Documentatie
	* User guide (Github, vendor neutraal) + Guide over de config
	* Alles wat hier besproken is: in documentatie voor Info Support
		* Waarom bepaalde keuzes?
		* Mag in wiki's.
	* Paar diagrammen over de architectuur