# Allgemeine Beschreibung

Dem Logging kann ein "Log Level" zugeordnet werden. Es gibt aktuell (Stand 07.2023) 6 verschiedene Log Level.

`Trace = 0`  
`Debug = 1`  
`Information = 2`  
`Warning = 3`  
`Error = 4`  
`Critical = 5`  

Mit dem Log Level kann eingeschränkt werden, welche Log-Nachrichten zur Laufzeit eingesehen werden können. Es gilt immer das das angegebene Log
Level einschließlich und alle darüberliegenden sichtbar sind. Wird beispielsweise das Log Level `Warning` angegeben, dann werden alle Log Nachrichten mit dem Level Warning, Error und Critical angezeigt. Durch das Log-Level kann also eingeschränkt werden, welche Log-Nachrichten zur Laufzeit wirklich angelegt werden.

![image](https://github.com/FuxwareLab/dotnet-logging/assets/74955089/faee0741-c670-4d26-b1f0-820fa006be3d)

# Warum gibt es Log Level ?

Während euch als Entwickler bei der Fehlerfindung im Programm vermutlich sehr viele Log-Nachrichten weiterhelfen, möchte man den Kunden zur produktiven Laufzeit nicht mit unnötig viel Ballast vollstopfen. Sehr viele Log-Nachrichten können die Performance eurer Anwendung beeinflussen. Außerdem könnt ihr als Entwickler mit den meisten Log-Nachrichten vermutlich etwas anfangen, der Support oder Anwender vermutlich nicht, hier sind eher Warnungen und Fehler interessant. 

# Wie gebe ich das Log Level an ?

## Direkte Mitgabe bei der Erzeugung eines Loggers

```csharp
var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddConsole();
    builder.SetMinimumLevel(LogLevel.Warning);
});

var logger = loggerFactory.CreateLogger("MyLogger");

```
Hier wird die LoggerFactory benutzt, um einen Konsolen-Logger zu erzeugen, der erst ab dem Log-Level Warning Log-Nachrichten verfasst.

## Eingabe über die Appsettings

```json
{
  "Logging": {
    "LogLevel": {
      "MyLogger": "Critical"
    }
  }
}
```

```csharp
var configBuilder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
var configuration =  configBuilder.Build();

var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddConsole();
    builder.AddConfiguration(configuration.GetSection("Logging"));
});

var logger = loggerFactory.CreateLogger("MyLogger");
```

Wir nutzen zuerst den ConfigurationBuilder, um die appsettings.json Datei zu laden. Nach dem Laden führen wir die .Build() Methode aus, um die eingelesenen Daten zu verarbeiten und das tatsächliche Configuration-Objekt zu erhalten. Dieses Objekt können wir danach der LoggerFactory mitgeben, um es bei der Logger-Erstellung zu berücksichtigen.

Wir haben hier an dieser Stelle ein paar Zeilen mehr Code produziert, allerdings auch die Möglichkeit das Log-Level in der JSON-Datei auszutauschen, ohne
die Anwendung neu bauen und beim Kunden deployen zu müssen.

**Bitte beachtet das wir hier alle Schritte manuell durchgeführt haben, in vielen Frameworks wird z.B. die appsettings.json automatisch eingelesen. Bei ASP.NET z.B. passiert dies vollautomatisch, so das der erste Code-Block mit dem ConfigurationBuilder komplett entfällt und die Arbeit noch mehr erleichtert wird.**