Obtain the list of tables from the database, then iterate over (perform a loop on) each table to export it to a SQL file.

SQL statement for getting the list of tables:

```
SHOW TABLES;
```

In C#:
```
using System;
using System.Data;
using MySql.Data.MySqlClient;

class Program
{
    static void Main(string[] args)
    {
        string connectionString = "Server=your_server; database=your_database; UID=your_username; password=your_password";

        DataTable dt = new DataTable();

        using (MySqlConnection conn = new MySqlConnection(connectionString))
        {
            conn.Open();

            using (MySqlCommand cmd = new MySqlCommand("SHOW TABLES;", conn))
            {
                using (MySqlDataAdapter da = new MySqlDataAdapter(cmd))
                {
                    da.Fill(dt);
                }
            }

            foreach (DataRow row in dt.Rows)
            {
                Console.WriteLine(row[0].ToString());
            }
        }
    }
}
```

Above SQL statement is sufficient **IF** your database doesn't have any **VIEW**.

> _A **VIEW** is a way to present a virtual table based on the result-set of an SQL statement. You may ask ChatGPT/Gemini for more details about **VIEW** in MySQL context._

If you database does have **VIEW**, then you need to exclude them in the backup process.

Use this SQL statement in stead:
```
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE 
TABLE_SCHEMA = 'databaseName' AND TABLE_TYPE = 'BASE TABLE';
```

Here's a complete example that demonstrate the idea:

```
using System;
using System.Data;
using MySqlConnector;
using System.IO;

namespace ConsoleApp_MySqlBackup
{
    internal class Program
    {
        static void Main(string[] args)
        {
            string timenow = DateTime.Now.ToString("yyyy-MM-dd_HHmm");

            string backupFolder = $@"D:\mysql backup\{timenow}";

            Directory.CreateDirectory(backupFolder);

            string databaseName = "test";
            string constr = $"server=localhost;user=root;pwd=password;database={databaseName};convertzerodatetime=true;";

            using (MySqlConnection conn = new MySqlConnection(constr))
            {
                using (MySqlCommand cmd = new MySqlCommand())
                {
                    using (MySqlBackup mb = new MySqlBackup(cmd))
                    {
                        cmd.Connection = conn;
                        conn.Open();

                        DataTable dtTables = new DataTable();

                        string sqlShowAllTables = $"SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = '{databaseName}' AND TABLE_TYPE = 'BASE TABLE';";

                        cmd.CommandText = sqlShowAllTables;

                        MySqlDataAdapter da = new MySqlDataAdapter(cmd);
                        da.Fill(dtTables);

                        foreach (DataRow dr in dtTables.Rows)
                        {
                            string tableName = dr["TABLE_NAME"] + "";

                            string sqlFile = $@"{backupFolder}\{tableName}.sql";

                            string sqlSelect = $"SELECT * FROM `{tableName}`;";

                            mb.ExportInfo.TablesToBeExportedDic[tableName] = sqlSelect;
                            mb.ExportToFile(sqlFile);
                        }
                    }
                }
            }
        }
    }
}

```