# Méthodes de mise à jour

## Introduction
Cette page documente toutes les méthodes de mise à jour disponibles dans le projet EFCore.Repository.

## Méthode `Update`
```csharp
public void Update<TEntity>(TEntity entity) where TEntity : class
{
    _context.Set<TEntity>().Update(entity);
}
