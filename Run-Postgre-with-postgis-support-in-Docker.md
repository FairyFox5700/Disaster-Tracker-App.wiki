### **Start Docker container**

`docker run --name postgresDb -p 5432:5432 -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=root -d postgis/postgis`

***

### **Run migrations**

`dotnet ef database update --project .\Tracking\DisasterTrackerApp.Dal --startup-project .\Tracking\DisasterTrackerApp.WebApi`

Update should end with failure

***

### **Connect to created on previous step DisasterTracker db and run**

`CREATE EXTENSION postgis;`


***

### **Run migrations again**


