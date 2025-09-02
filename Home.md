# 🏠 Bienvenue sur le Wiki de `AhmedOumezzine.EFCore.Repository`

> **"Un repository générique bien conçu n’est pas une abstraction inutile — c’est un levier de productivité."**

Ce projet propose une **implémentation légère, flexible et moderne** du **pattern Repository générique** pour **Entity Framework Core**, conçue pour **accélérer le développement** sans sacrifier la souplesse.

---

## 🔍 Pourquoi utiliser ce Repository ?

Le pattern Repository divise… mais **il a aussi ses avantages** :
- ✅ Réduit la duplication de code CRUD
- ✅ Centralise la logique de base de données
- ✅ Facilite les tests unitaires
- ✅ Compatible avec le soft delete, la pagination, les projections, etc.
- ✅ Léger, extensible, et **100 % compatible .NET 6/7/8/9**

> 💡 **Vous n’êtes pas obligé de tout utiliser** :  
> Intégrez seulement les parties dont vous avez besoin.  
> Vous pouvez combiner ce repository avec des repositories spécifiques (`IProductRepository`, etc.).

---

## 📚 Documentation

Explorez les sections suivantes pour découvrir les fonctionnalités disponibles :

| 🔧 Section | 📌 Description |
|----------|----------------|
| [Configuration](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/Configuration-et-Enregistrement-des-Services) | Intégration avec DI dans ASP.NET Core, Minimal API, etc. |
| [AddRepository](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/M%C3%A9thodes-d'Ajout) | Ajout d'entités (synchrone, asynchrone, bulk) |
| [UpdateRepository](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/M%C3%A9thodes-de-mise-%C3%A0-jour) | Mise à jour d'entités et bulk update |
| [DeleteRepository](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/M%C3%A9thodes-de-Suppression) | Suppression (soft/hard delete, bulk) |
| [GetListAsyncRepository](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/M%C3%A9thodes-de-R%C3%A9cup%C3%A9ration-de-Liste) | Récupération de listes (filtres, pagination, projections) |
| [SqlRepository](https://github.com/ahmedOumezzine/EFCore.Repository/wiki/M%C3%A9thodes-de-Requ%C3%AAtes-SQL) | Requêtes SQL brutes et procédures stockées |


---

## 🚀 Fonctionnalités clés

| Fonctionnalité | Supportée ? | Détails |
|---------------|------------|--------|
| ✅ Soft Delete | Oui | `IsDeleted`, `DeletedOnUtc` |
| ✅ Pagination | Oui | `PaginatedList<T>` |
| ✅ Projections | Oui | `Select` vers DTO |
| ✅ Specifications | Oui | Réutilisation de critères |
| ✅ Transactions | Oui | `BeginTransactionAsync()` |
| ✅ Raw SQL | Oui | `ExecuteSqlCommandAsync`, `GetFromRawSqlAsync` |
| ✅ Bulk Operations | Oui | `UpdateFromQueryAsync`, `DeleteFromQueryAsync` |
| ✅ Async par défaut | Oui | Meilleures performances |
| ✅ Testable | Oui | Compatible avec Moq, SQLite en mémoire |

---

## 💼 À propos du projet

`AhmedOumezzine.EFCore.Repository` est une bibliothèque open source conçue pour **simplifier les opérations courantes avec Entity Framework Core**, tout en restant **légère, performante et facile à étendre**.

🔧 **Fine layer** : Pas d’abstraction excessive — juste ce qu’il faut.  
📦 **NuGet-ready** : Prêt à être packagé et publié.  
🧪 **Testé** : Conçu pour être testé facilement avec SQLite ou InMemory.

🔗 **Dépôt GitHub** : [[Lien vers votre repo](https://github.com/ahmedOumezzine/EFCore.Repository)]  

---

## 📄 Licence

Ce projet est publié sous licence **MIT** — libre d’utilisation, modification et distribution, **même à des fins commerciales**.

[[Consultez la licence complète](https://github.com/ahmedOumezzine/EFCore.Repository/blob/main/LICENSE.txt)](LICENSE)

---

## 💬 Feedback & Contributions

Nous apprécions vos retours !  
👉 Si vous manquez de fonctionnalités, **ouvrez une issue** ou **proposez une PR**.

Ce repository est **facile à étendre**, et les contributeurs sont **les bienvenus** !

---

## 📧 Contact

Pour toute question, suggestion ou collaboration :

📧 **Email** : [ahmedoumezzine@outlook.fr](mailto:ahmedoumezzine@outlook.fr)  
🐞 **Issues GitHub** : [Ouvrir une issue](https://github.com/ahmedOumezzine/EFCore.Repository/issues)

---

> 🎯 **Objectif** : Faire de EF Core une expérience fluide, sans se réinventer la roue à chaque projet.