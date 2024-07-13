# Configurations et Paramètres

# Méthode `AddGenericRepository<TDbContext>`

## Description

Ajoute les services de repository génériques au conteneur d'injection de dépendances de .NET.

## Paramètres

- **TDbContext** : Votre <see cref="DbContext"/> EF Core.
- **IServiceCollection services** : Le type à étendre.
- **ServiceLifetime lifetime** : La durée de vie du service. Par défaut, `ServiceLifetime.Scoped`.

## Retourne

Retourne <see cref="IServiceCollection"/>.

## Exceptions

- **ArgumentNullException** : Lancée si `services` est `null`.

## Exemple d'Utilisation

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDbContext<MyDbContext>(options =>
            options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));

        services.AddGenericRepository<MyDbContext>();
        
        // Autres services...
    }
}
