# Understanding Rows Counting Before Export Process in MySqlBackup.NET

This is used for progress reporting.

There are two main approaches to get total rows in MySQL:

**1. Using INFORMATION_SCHEMA.TABLES:**
```sql
SELECT TABLE_ROWS
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'your_database_name' AND TABLE_NAME = 'your_table_name';
```

**2. Using SELECT COUNT(*):**
```sql
SELECT COUNT(*) FROM tablename;
```

The key difference is that `INFORMATION_SCHEMA.TABLES` provides an approximate row count (especially for InnoDB tables) but is extremely fast since it uses cached values. On the other hand, `SELECT COUNT(*)` gives you the exact row count but can be significantly slower on large tables.

## How MySqlBackup.NET Handles This

MySqlBackup.NET provides flexibility through the `ExportInfo.GetTotalRowsMode` property, which offers three options:

```csharp
public enum GetTotalRowsMethod
{
    Skip = 1,
    InformationSchema = 2,
    SelectCount = 3
}
```

**Example usage:**
```csharp
using(var conn = new MySqlConnection(constr))
using(var cmd = conn.CreateCommand())
using(var mb = new MySqlBackup(cmd))
{
    conn.Open();
    mb.ExportInfo.GetTotalRowsMode = GetTotalRowsMethod.InformationSchema;
    mb.ExportToFile(sqlFile);
}
```

## Version Changes and Defaults

- **Prior to v2.6:** Default was `GetTotalRowsMethod.InformationSchema` for speed, but with approximate counts
- **Starting from v2.6:** Default changed to `GetTotalRowsMethod.SelectCount` for accuracy, but with slower initialization
- **Next release:** Will default to `GetTotalRowsMethod.Skip` since many users don't need progress reporting

## Recommendation

For accurate progress reporting, I recommend explicitly setting:
```csharp
mb.ExportInfo.GetTotalRowsMode = GetTotalRowsMethod.SelectCount;
```

If you don't need progress reporting, you can improve performance by using:
```csharp
mb.ExportInfo.GetTotalRowsMode = GetTotalRowsMethod.Skip;
```

## Working Example

Here is a video demo showing accurate progress reporting in ASP.NET Web Forms:

**Demo Video:** https://www.youtube.com/watch?v=ToFVn9AgYMw

**Source Code:**
- Frontend (https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/source%20code/TestDebugASPNET/pages/ProgressReport2.aspx)
- Backend API (https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/source%20code/TestDebugASPNET/pages/apiProgressReport2.aspx.cs)

**Tech Stack:** ASP.NET Web Forms, MySQL, MySqlBackup.NET, pure HTML/CSS/JavaScript (no server controls, zero viewstate)

Cheers