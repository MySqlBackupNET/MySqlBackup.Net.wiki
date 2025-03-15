Last update: Oct 17, 2021

# Basic Usage

This guide assumes that you have already familiar with MySQL Dot Net Connector with the minimum knowledge of performing **SELECT**, **INSERT**, **UPDATE**, **DELETE** by using **MySql.Data.DLL**.

Add this `using statement` before coding

```C#
using MySql.Data.MySqlClient;
```

## Simple Export Example

```C#
string constring = "server=localhost;user=root;pwd=qwerty;database=test;";
string file = "C:\\backup.sql";
using (MySqlConnection conn = new MySqlConnection(constring))
{
    using (MySqlCommand cmd = new MySqlCommand())
    {
        using (MySqlBackup mb = new MySqlBackup(cmd))
        {
            cmd.Connection = conn;
            conn.Open();
            mb.ExportToFile(file);
            conn.Close();
        }
    }
}
```

## Simple Import Example
```C#
string constring = "server=localhost;user=root;pwd=qwerty;database=test;";
string file = "C:\\backup.sql";
using (MySqlConnection conn = new MySqlConnection(constring))
{
    using (MySqlCommand cmd = new MySqlCommand())
    {
        using (MySqlBackup mb = new MySqlBackup(cmd))
        {
            cmd.Connection = conn;
            conn.Open();
            mb.ImportFromFile(file);
            conn.Close();
        }
    }
}
```

Above examples will export and import a MySQL database with default options.

## Customize Export and Import Behavior

There are some options that can be modified the export and import behavior. These options are defined in

* `MySqlBackup.ExportInfo`
* `MySqlBackup.ImportInfo`

Example of customized export behavior: You want to:
* Only export table's structures
* Don't export rows of data

Sample Codes:

```C#
string constring = "server=localhost;user=root;pwd=1234;database=test1;";
string file = "Y:\\backup.sql";
using (MySqlConnection conn = new MySqlConnection(constring))
{
    using (MySqlCommand cmd = new MySqlCommand())
    {
        using (MySqlBackup mb = new MySqlBackup(cmd))
        {
            cmd.Connection = conn;
            conn.Open();
            mb.ExportInfo.ExportTableStructure = true;
            mb.ExportInfo.ExportRows = false;
            mb.ExportToFile(file);
        }
    }
}
```
### Full List of ExportInfo Options

**`ExportInfo.GetDocumentHeaders(cmd)`**

return: `List<string>`<br />
default value: Demonstrated in test app.<br />
Gets the list of document headers.

**`ExportInfo.SetDocumentHeaders(List<string>)`**

Sets the document headers.

**`ExportInfo.GetDocumentFooters()`**

return: `List<string>`<br />
default value: demonstrated in test app.<br />
Gets the document footers.

**`ExportInfo.SetDocumentFooters(List<string>)`**

Sets the document headers.

**`ExportInfo.ExcludeTables - List<string>`**

default value: empty list<br />
Gets or Sets the tables (black list) that will be excluded for export. The rows of the these tables will not be exported too.

**`ExportInfo.TablesToBeExportedList - List<string>`**

default value: empty list<br />
Gets or Sets the list of tables that will be exported. If none, all tables will be exported.

**`ExportInfo.TablesToBeExportedDic - Dictionary<string, string>`**

default value: empty dictionary<br />
Gets or Sets the tables that will be exported with custom SELECT defined.<br />
If none or empty, all tables and rows will be exported.<br />
Key = Table's Name. Value = Custom SELECT Statement.<br />
Example 1: SELECT * FROM `product` WHERE `category` = 1; <br />
Example 2: SELECT `name`,`description` FROM `product`;<br />

**`ExportInfo.RecordDumpTime - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Dump Time should recorded in dump file.

**`ExportInfo.AddCreateDatabase - bool`**

default value: false<br />
Gets or Sets a value indicates whether the SQL statement of "CREATE DATABASE" should be added into dump file.

**`ExportInfo.AddDropDatabase - bool`**

default value: false<br />
Gets or Sets a value indicates whether the SQL statement of "DROP DATABASE" should be added into dump file.

**`ExportInfo.ExportTableStructure - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Table Structure (CREATE TABLE) should be exported.

**`ExportInfo.AddDropTable - bool`**

default value: true<br />
Gets or Sets a value indicates whether the SQL statement of "DROP TABLE" should be added into the dump file.

**`ExportInfo.ResetAutoIncrement - bool`**

default value: false<br />
Gets or Sets a value indicates whether the value of auto-increment of each table should be reset to 1.

**`ExportInfo.ExportRows - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Rows should be exported.

**`ExportInfo.MaxSqlLength - int`**

default value: 5 * 1024 * 1024 (5mb)<br />
Gets or Sets the maximum length for combining multiple INSERTs into single sql.<br />
Default value is 5MB.<br />
Only applies if RowsExportMode = "INSERT" or "INSERTIGNORE" or "REPLACE".
<br />This value will be ignored if RowsExportMode = ONDUPLICATEKEYUPDATE or UPDATE.

**`ExportInfo.ExportProcedures - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Stored Procedures should be exported.

**`ExportInfo.ExportFunctions - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Stored Functions should be exported.

**`ExportInfo.ExportTriggers - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Stored Triggers should be exported.

**`ExportInfo.ExportViews - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Stored Views should be exported.

**`ExportInfo.ExportEvents - bool`**

default value: true<br />
Gets or Sets a value indicates whether the Stored Events should be exported.

**`ExportInfo.IntervalForProgressReport - int`**

default value: 100<br />
Gets or Sets a value indicates the interval of time (in miliseconds) to raise the event of ExportProgressChanged.

**`ExportInfo.ScriptsDelimiter - string`**

default value: `|`<br />
Gets or Sets the delimiter used for exporting Procedures, Functions, Events and Triggers.

**`ExportInfo.ExportRoutinesWithoutDefiner - bool`**

default value: true<br />
Gets or Sets a value indicates whether the exported Scripts (Procedure, Functions, Events, Triggers, Events) should exclude DEFINER.

**`ExportInfo.RowsExportMode - enum RowsDataExportMode`**

default value: Insert<br />
Gets or Sets a enum value indicates how the rows of each table should be exported.<br />
INSERT = The default option. Recommended if exporting to a new database. If the primary key existed, the process will halt;<br />
INSERT IGNORE = If the primary key existed, skip it;<br />
REPLACE = If the primary key existed, delete the row and insert new data;<br />
OnDuplicateKeyUpdate = If the primary key existed, update the row. If all fields are primary keys, it will change to INSERT IGNORE;<br />
UPDATE = If the primary key is not existed, skip it and if all the fields are primary key, no rows will be exported.

**`ExportInfo.WrapWithinTransaction - bool`**

default value: false<br />
Gets or Sets a value indicates whether the rows dump should be wrapped with transaction.<br />
Recommended to set this value to FALSE if using RowsExportMode = "INSERT" or "INSERTIGNORE" or "REPLACE", else TRUE.

**`ExportInfo.TextEncoding - System.Text.Encoding`**

default value: `UTF8Encoding(false)`<br />
Gets or Sets a value indicates the encoding to be used for exporting the dump. Default = UTF8Coding(false)

**`ExportInfo.BlobExportMode  - enum BlobDataExportMode`**

default value: BlobDataExportMode.HexString<br />
Gets or Sets a enum value indicates how the BLOB should be exported.<br />
HexString = Hexa Decimal String (default);<br />
BinaryChar = char format.<br />
Note: Export BLOB into Binary Char is not intended for real deploy usage at the moment. Exporting into BinaryChar will raise an exception which attempt to alarm the developers that this function is meant for development and debugging purposes.

**`ExportInfo.BlobExportModeForBinaryStringAllow - bool`**

default value: false<br />
If you wish to help to debug, fix or develop the function of exporting BLOB into binary char format (`BlobExportMode=BinaryChar`), set this value to `true`.

**`ExportInfo.GetTotalRowsMode - enum BlobDataExportMode`**

default value: InformationSchema<br />
Gets or Sets a value indicates the method of how the total rows value is being obtained.<br />
This function is useful if you are developing a progress bar<br />.
InformationSchema = Fast, but approximate value;<br />
SelectCount = Slow but accurate;<br />
Skip = Skip obtaining total rows. Use this option if you are not doing any progress report.

**`ExportInfo.EnableComment - Boolean`**

default value: True<br />
Gets or Sets a value indicates whether the comments should be included in the dump content.

**`ExportInfo.InsertLineBreakBetweenInserts - Boolean`**

default value: false<br />
Gets or Sets a value indicates whether the multiple combined inserts should be separated into multi lines.

**`ExportInfo.AdjustColumnValue `**

Added in v2.3.9 (March 12, 2025)
Read more about this at dedicated wiki page: https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Adjust-Column-Value

### Full List of ImportInfo Options

**`ImportInfo.IntervalForProgressReport - int`**

default value: 100<br />
Gets or Sets a value the interval of miliseconds should MySqlBackup report the progress.

**`ImportInfo.IgnoreSqlError - bool`**

default value: false<br />
Gets or Sets a value indicates whether SQL errors occurs in import process should be ignored.

**`ImportInfo.ErrorLogFile - string`**

default value: string.empty
Gets or Sets the file path used to log error messages.