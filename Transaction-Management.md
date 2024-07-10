# Gestion des transactions

## Introduction
Cette page documente la gestion des transactions dans le projet EFCore.Repository.

## Début et commit d'une transaction
```csharp
public void PerformTransaction()
{
    using (var transaction = _context.Database.BeginTransaction())
    {
        try
        {
            // Opérations de base de données ici

            _context.SaveChanges();

            transaction.Commit();
        }
        catch (Exception)
        {
            transaction.Rollback();
            throw;
        }
    }
}
