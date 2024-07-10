# Méthodes de suppression

## Introduction
Cette page documente toutes les méthodes de suppression disponibles dans le projet EFCore.Repository.

## Méthode `Delete`
```csharp
public void Delete<TEntity>(TEntity entity) where TEntity : class
{
    _context.Set<TEntity>().Remove(entity);
}
