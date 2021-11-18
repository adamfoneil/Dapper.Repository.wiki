# Dapper.Repository.DbContext [DbContext.cs](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs)
## Properties
- ILogger [Logger](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L14)
- [TUser](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L7) [User](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L15)
- char [StartDelimiter](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L18)
- char [EndDelimiter](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L19)
- string [SelectIdentityCommand](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L20)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L17)
 ()
- Task\<TUser\> [GetUserAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L22)
 ()
- Task [LogoutAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L33)
 ()
- void [ClearUser](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L42)
 ()

# Dapper.Repository.DbContext [DbContext.cs](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs)
## Properties
- ILogger [Logger](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L14)
- [TUser](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L7) [User](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L15)
- char [StartDelimiter](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L18)
- char [EndDelimiter](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L19)
- string [SelectIdentityCommand](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L20)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L17)
 ()
- Task\<TUser\> [GetUserAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L22)
 ()
- Task [LogoutAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L33)
 ()
- void [ClearUser](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/DbContext.cs#L42)
 ()

# Dapper.Repository.Repository [Repository.cs](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs)
## Methods
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L30)<TKey>
 (TKey id, [ IDbTransaction txn ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L36)
 (object criteria, [ IDbTransaction txn ])
- Task\<TModel\> [SaveAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L42)<TModel>
 (TModel model, [ IEnumerable<string> columnNames ], [ IDbTransaction txn ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L77)<TModel>
 (TModel model, [ IDbTransaction txn ])
- Task\<TModel\> [MergeAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L102)<TModel>
 (TModel model, [ Action<TModel, TModel> onExisting ], [ IDbTransaction txn ])

# Dapper.Repository.Repository [Repository.cs](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs)
## Methods
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L30)<TKey>
 (TKey id, [ IDbTransaction txn ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L36)
 (object criteria, [ IDbTransaction txn ])
- Task\<TModel\> [SaveAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L42)<TModel>
 (TModel model, [ IEnumerable<string> columnNames ], [ IDbTransaction txn ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L77)<TModel>
 (TModel model, [ IDbTransaction txn ])
- Task\<TModel\> [MergeAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L102)<TModel>
 (TModel model, [ Action<TModel, TModel> onExisting ], [ IDbTransaction txn ])
