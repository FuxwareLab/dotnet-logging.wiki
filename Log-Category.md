# Allgemeine Beschreibung
Die "Log Category" ist ein Hilfsmittel, um zur Laufzeit verschiedenen Klassen/Services die am Logging teilnehmen, voneinander unterscheiden zu können. Es könnte jedem Log die selbe Category mitgegeben werden, normalerweise versucht man sich hier allerdings etwas geordneter aufzustellen. In der Regel ist es sinnvoll nicht jedem Log seinen eigenen Namen zu geben, sondern gewisse Themen/Domänen aufzubauen in denen man beim Logging unterscheiden möchte, daher auch der Name Category. Jedem Log einen eigenen Namen bzw. eine eigene Category zu geben, ist dennoch ein probates Mittel und kann je nach Konventionen der Entwicklungsabteilung demnach auch umgesetzt werden.

# Wie wird die Log Category gesetzt ?
Die Log Category wird bei Erzeugung mit der LoggerFactory gesetzt.

```csharp
//Erstellung der Factory
var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddConsole();
});

//Erstellung der Logger mit Category-Name
var invoiceLogger = loggerFactory.CreateLogger("Invoice");
var supportTicketLogger = loggerFactory.CreateLogger("SupportTicket");
```

Bitte beachtet das wenn ihr in einer Umgebung mit beispielsweise Dependency Injection (DI) arbeitet und dort die generische Variante vom Interface ILogger verwendet, der generische Typ als Category-Name genommen wird. Beispiel:

```csharp
var invoiceLogger = loggerFactory.CreateLogger("Invoice");

// Ist Equivalent zu einer Dependency-Injection mit

public class InvoiceController(ILogger<Invoice> logger) 
{
  // ...
}

```
Ihr habt also bei der Dependency-Injection die Möglichkeit, über den generischen Typ T einen Category-Name mitzuliefern und solltet dieses Feature auch nutzen.