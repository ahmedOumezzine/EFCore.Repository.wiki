# Configurations et Paramètres

## Introduction
Cette page documente les configurations et les paramètres disponibles dans le projet EFCore.Repository.

## Exemple de configuration globale
```csharp
public class AppSettings
{
    public string ConnectionString { get; set; }
    public bool EnableLogging { get; set; }
}
