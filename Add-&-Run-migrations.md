## add a new migration

1. cd to root directory
2. run command:

 `dotnet ef migrations add InitialSchema -p DisasterTrackerApp.Dal/DisasterTrackerApp.Dal.csproj -c DisasterTrack
erContext -s DisasterTrackerApp.WebApi/DisasterTrackerApp.WebApi.csproj`


## update database

1. cd to root directory
2. run command:

`dotnet ef database update  -p DisasterTrackerApp.Dal/DisasterTrackerApp.Dal.csproj -c DisasterTrackerContext -s
 DisasterTrackerApp.WebApi/DisasterTrackerApp.WebApi.csproj`
