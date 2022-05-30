Using this package, you can implement a solution for tracking updates and deletions in your application as they happen. This works seamlessly within standard crud operations [SaveAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L40) and [DeleteAsync](https://github.com/adamfoneil/Dapper.Repository/blob/master/Dapper.Repository/Repository.cs#L76).

I don't have a fully open source example, but I'll share all necessary code snippets to give you enough context to implement your own approach. A complex feature like this with several moving pieces comes with some opinions as to how it should work. I felt this undercut the value of a standalone package. I'd rather share my approach than attempt to prescribe a singular, standard solution.

1. Decide how you want to store change history. In my case I have a pair of tables in their own schema `changes.Deletion` and `changes.Update`.
<details>
    <summary>Source</summary>

```csharp
    [Table("Deletion", Schema = "changes")]
    public class RowDelete
    {
        public int Id { get; set; }

        [Required]
        [MaxLength(50)]
        public string UserName { get; set; }

        /// <summary>
        /// user local time
        /// </summary>
        public DateTime Timestamp { get; set; }

        [MaxLength(100)]
        [Required]
        public string TableName { get; set; }

        public int RowId { get; set; }

        /// <summary>
        /// json blob of deleted row
        /// </summary>
        [Required]
        public string RowData { get; set; }
    }

[Table("Update", Schema = "changes")]
    public class RowUpdate
    {   
        public int Id { get; set; }

        [Required]
        [MaxLength(50)]
        public string UserName { get; set; }

        /// <summary>
        /// user local time
        /// </summary>
        public DateTime Timestamp { get; set; }
        
        [MaxLength(100)]
        [Required]
        public string TableName { get; set; }

        public int RowId { get; set; }

        /// <summary>
        /// json info about changed values (serialized from Changes property)
        /// </summary>
        [Required]
        public string ChangeData { get; set; }
    }
```
</details>