The idea is to build the project in .NET Core.

We can test this out with a simple Console App.

![07](https://user-images.githubusercontent.com/646615/151374550-e07b17e8-e7d5-4b05-83f5-4acd42f7c7f2.png)

Starts by creating a .net core Console linux project:

![01](https://user-images.githubusercontent.com/646615/151099139-d84e64ce-9107-44c7-ba39-1f4103834480.png)

Check the project properties, ensure the project is built with .NET Core framework:

![02](https://user-images.githubusercontent.com/646615/151099158-7c6601dc-e9c4-400b-887a-75bced677f1f.png)

Install Nuget Package of MySqlBackup.NET (with MySqlConnector):

![03](https://user-images.githubusercontent.com/646615/151099167-51975ae3-cafa-4a3b-85cf-201269e58f29.png)

A simple sample code to test out:
```c#
static void Main(string[] args)
{
    try
    {
        Console.WriteLine("Enter the MySQL Connection String: ");
        Console.WriteLine();

        string constr = Console.ReadLine();

        Console.WriteLine();
        Console.WriteLine();

        Console.WriteLine(("Begin MySQL backup process..."));

        string folder = Environment.CurrentDirectory;
        string file = Path.Combine(folder, "backup.sql");

        using (MySqlConnection conn = new MySqlConnection(constr))
        {
            using (MySqlCommand cmd = new MySqlCommand())
            {
                using (MySqlBackup mb = new MySqlBackup(cmd))
                {
                    conn.Open();
                    cmd.Connection = conn;

                    mb.ExportToFile(file);

                    conn.Close();
                }
            }
        }

        Console.WriteLine("MySQL backup file saved at: " + file);
    }
    catch (Exception ex)
    {
        Console.WriteLine();
        Console.WriteLine("Error: " + ex.Message);
    }

    Console.WriteLine();
    Console.WriteLine("Press any key to exit...");

    Console.ReadKey();
}
```

Next, is to publish the project for .NET Core (Linux):

![08](https://user-images.githubusercontent.com/646615/151377226-a4d448e5-3496-442c-8e28-0920ba9eac63.png)

![04](https://user-images.githubusercontent.com/646615/151099175-01f836f8-03df-4366-a6b3-1c8196420982.png)

In above example, the Linux compiled binaries are located at:

```
\bin\Release\netcoreapp3.1\publish\linux-x64
```
Copy the DLL in above folder and paste it to your **CentOS**

At the **CentOS**, make sure that you have installed **Dotnet** runtime by following command:
```
sudo dnf install dotnet-sdk-<version>
```
For example:
```
sudo dnf install dotnet-sdk-3.1
sudo dnf install dotnet-sdk-5.0
```
Assume that you have copied your .NET Core DLL files at the following folder:
```
/home/<username>/testapp
```
Then you can test out your app with following command:
```
cd /home/admin/testapp
dotnet ConsoleApp.dll
```
Here is the sample source code for your referrence:

[ConsoleApp2.zip](https://github.com/MySqlBackupNET/MySqlBackup.Net/files/7938714/ConsoleApp2.zip)

## Run .NET Core App without installing dotnet runtime

Above method requires CentOS to install the dotnet runtime by executing the following command:
```
sudo dnf install dotnet-sdk-3.1
sudo dnf install dotnet-sdk-5.0
```
But however, the .NET Core App can also be run without installing dotnet runtime, which is by compiling the project into single "self-contained" binary.

Here is the screenshot for publishing the "self-contained" binary:

![05](https://user-images.githubusercontent.com/646615/151179683-ff2ab63f-3fdb-4233-8630-b2808359d76d.png)

Here is the example of how it looks like after publishing, there is only 1 single file:

![06](https://user-images.githubusercontent.com/646615/151179929-cab88c78-f5f7-466e-997d-e6702846e8a5.png)

Copy the compiled binary to CentOS

At the terminal, browse to the folder that contains the self-contained binary, for example:
```
cd /home/admin/testapp
```
Next, is to allow execution permission to the file:
```
sudo chmod 777 ConsoleApp2
```
Run the app:
```
./ConsoleApp2
```
For more information on publishing "self-contained" binary, read more at:

https://docs.microsoft.com/en-us/dotnet/core/deploying/single-file