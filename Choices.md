# Waarom bepaalde keuzes?
## Trigger
Onderzoek naar alle triggers: Webhook, CI/CD pipeline, ...  
 -> Webhook niet mogelijk voor private repositories = deal breaker, want geen value voor Info Support.  
 -> CI/CD pipeline opzetten (in github = github actions)  
 -> Custom github action = gemakkelijker opzetten als eindgebruiker in github.  

## Hoe tool gebruiken na trigger?
### Lokaal runnen of op service runnen?
Gaan we tool lokaal runnen of op de service runnen?  
 -> Op service tool runnen  
 -> Hoe te analyseren code daar krijgen?  
 -> Terug clone probleem of zip sturen  
 -> Grote zips niet goed  

 -> Lokaal runnen (zoals Sonarqube)  
 -> Tool binnen halen en runnen in pipeline  
 -> Data versturen naar service via API  

## Plugin systeem

Eerst dachten we Nuget packages te kunnen gebruiken als plugin system maar TODOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO

