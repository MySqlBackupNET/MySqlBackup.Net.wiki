# Understanding the Parallel Import Mechanism in MySqlBackup.NET v2.6.2

_Date: July 12th, 2025_

_Tip: From a human perspective, there's virtually no noticeable performance difference between the different import methods._

Note: Start from v2.6,2, MySqlBackup.NET is running import in parallel mode by default.

```csharp
using (var conn = new MySqlConnection(constr))
using (var cmd = conn.CreateCommand())
using (var mb = new MySqlBackup(cmd))
{
    conn.Open();

    // enabled by default in 2.6, turn off this to run in legacy single thread
    mb.ImportInfo.EnableParallelProcessing = true;
    mb.ImportFromFile(@"C:\backup.sql");
}
```
Here's the illustration diagram:

![MySqlBackup.NET v2.6.2 Import Single Thread](https://raw.githubusercontent.com/MySqlBackupNET/MySqlBackup.Net/refs/heads/master/wiki/mysqlbackupnet-import-single-thread.png)

----

![MySqlBackup.NET v2.6.2 Import Parallel Processing](https://raw.githubusercontent.com/MySqlBackupNET/MySqlBackup.Net/refs/heads/master/wiki/mysqlbackupnet-import-parallel.png)

## Benchmark

| Method | Batch Test 1 | Batch Test 2 | Average |
|--------|--------------|--------------|---------|
| MySqlBackup.NET<br>Import Single Thread | 66s 162ms<br>69s 610ms<br>70s 153ms | 66s 387ms<br>70s 188ms<br>70s 137ms | 68s 773ms |
| MySqlBackup.NET<br>Import Parallel | 64s 063ms<br>64s 094ms<br>64s 469ms | 65s 469ms<br>66s 141ms<br>65s 844ms | 65s 013ms |
| mysql.exe | 64s 625ms<br>62s 619ms<br>63s 016ms | 66s 922ms<br>64s 516ms<br>64s 655ms | 64s 392ms |

```
Date Report              : July 12th, 2025

Hardware

Operating System         : Windows 10 Pro x64 (version 10.0.19045, build: 19045)
Processor                : Intel(R) Core(TM) i7-4770S CPU @ 3.10GHz (4 cores, 8 threads)
Hard Disk                : Samsung SSD 870 EVO 500GB
RAM                      : 16GB DDR3 1600Mhz

MySQL

Community Server         : 8.4.5
InnoDB Tables            : 5
Total Rows               : 685,000 rows
Database Size            : 680 MB
SQL Dump Size            : 978 MB (1.02 GB)
max_allowed_packet       : 999M
innodb_buffer_pool_size  : 512 MB (536870912 bytes)
Server Throughput        : 15.19 MB/sec, 10,637 rows/sec

Performance Results

mysql.exe                : 64.4s
MySqlBackup.NET Parallel : 65.0s (+0.9%)
MySqlBackup.NET Standard : 68.8s (+6.8%)
```

The test results show small differences between the three import methods, but these differences are too small to matter in real world use. The import process is already limited by the MySQL server itself, which uses about 95% of the total time to process large amounts of data (which is the bottleneck). The small performance differences show that MySqlBackup.NET is already working at the most optimal state. Further improvements or optimization would not produce any further meaningful performance gain.

