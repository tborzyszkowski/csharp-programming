# Temat 8: Plugin System - Dynamic Assembly Loading

## 🔌 Czym jest Plugin System?

**Plugin System** = dynamiczne załadowanie assembly w runtime, odkrycie klas
spełniających kontrakt i kontrolowane utworzenie instancji.

Plugin nie jest bezpieczny tylko dlatego, że implementuje `IPlugin`. Kod DLL
uruchamia się w procesie aplikacji i może mieć dostęp do tych samych zasobów.
Dla niezaufanego kodu potrzebujesz osobnego procesu, ograniczonych uprawnień
i komunikacji przez jawny protokół; `Assembly.LoadFrom` nie jest sandboxem.

```csharp
// Compile-time: znasz wszystkie kody
typeof(MyClass);

// Runtime: zaladuj nieznane DLL i użyj klas
Assembly asm = Assembly.LoadFrom("MyPlugin.dll");
Type pluginType = asm.GetType("MyPlugin.CalculatorPlugin");
IPlugin plugin = (IPlugin)Activator.CreateInstance(pluginType);
```

---

## 📚 Assembly.LoadFrom vs LoadFile

### LoadFrom - kontekst ładowania

```csharp
// Załaduj DLL z pliku
string path = "C:\\Plugins\\MyPlugin.dll";
Assembly asm = Assembly.LoadFrom(path);

// Properties
Console.WriteLine($"Name: {asm.GetName().Name}");
Console.WriteLine($"Version: {asm.GetName().Version}");

// Get all types
var types = asm.GetTypes();
foreach (var type in types)
    Console.WriteLine($"  - {type.Name}");
```

### LoadFile - inna semantyka ładowania

```csharp
// LoadFile - nie rozwiązuje automatycznie całego problemu zależności
Assembly asm = Assembly.LoadFile("C:\\path\\to\\plugin.dll");

// Wybór zależy od AssemblyLoadContext, zależności i możliwości unload.
```

Nowoczesny plugin manager zwykle używa własnego `AssemblyLoadContext`,
często collectible, aby kontrolować rozwiązywanie zależności i ewentualne
zwolnienie assembly. Wspólny kontrakt (`IPlugin`) powinien pochodzić ze
stabilnego, współdzielonego assembly; duplikat interfejsu załadowany z innego
kontekstu nie jest tym samym typem CLR.

---

## 🔍 Plugin Discovery

```csharp
// Interfejs pluginu
public interface IPlugin
{
    string Name { get; }
    string Version { get; }
    void Execute();
}

// Załaduj i odkryj pluginy
public class PluginLoader
{
    public List<IPlugin> LoadPlugins(string pluginDirectory)
    {
        var plugins = new List<IPlugin>();
        
        // Znajdź wszystkie DLL
        var dllFiles = Directory.GetFiles(pluginDirectory, "*.dll");
        
        foreach (var dllPath in dllFiles)
        {
            try
            {
                // Załaduj assembly
                var asm = Assembly.LoadFrom(dllPath);
                
                // Znajdź klasy implementujące IPlugin
                var pluginTypes = asm.GetTypes()
                    .Where(t => typeof(IPlugin).IsAssignableFrom(t) && 
                               !t.IsInterface && 
                               !t.IsAbstract)
                    .ToList();
                
                // Instancjonuj każdy plugin
                foreach (var pluginType in pluginTypes)
                {
                    try
                    {
                        var plugin = (IPlugin)Activator.CreateInstance(pluginType);
                        plugins.Add(plugin);
                        
                        Console.WriteLine($"✓ Loaded: {plugin.Name} v{plugin.Version}");
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine($"✗ Failed to create {pluginType.Name}: {ex.Message}");
                    }
                }
            }
            catch (ReflectionTypeLoadException ex)
            {
                Console.WriteLine($"✗ Failed types in {Path.GetFileName(dllPath)}");
                foreach (var loaderException in ex.LoaderExceptions)
                    Console.WriteLine($"  - {loaderException?.Message}");
            }
        }
        
        return plugins;
    }
}

// Użycie
var loader = new PluginLoader();
var plugins = loader.LoadPlugins("C:\\Plugins");

foreach (var plugin in plugins)
    plugin.Execute();
```

---

## 🏷️ Plugin Attributes - Metadata

```csharp
// Atrybut dla metadanych pluginu
[AttributeUsage(AttributeTargets.Class)]
public class PluginAttribute : Attribute
{
    public PluginAttribute(string name, string version)
    {
        Name = name;
        Version = version;
    }
    
    public string Name { get; }
    public string Version { get; }
    public string? Description { get; set; }
    public string? Author { get; set; }
}

// Plugin z atrybutem
[Plugin("Calculator", "1.0", 
    Description = "Math operations",
    Author = "Alice")]
public class CalculatorPlugin : IPlugin
{
    public string Name => "Calculator";
    public string Version => "1.0";
    
    public void Execute()
    {
        Console.WriteLine("Running calculator...");
    }
}

// Odkryj metadata z atrybutów
var type = typeof(CalculatorPlugin);
var attr = type.GetCustomAttribute<PluginAttribute>();
Console.WriteLine($"Plugin: {attr?.Name} v{attr?.Version}");
Console.WriteLine($"Description: {attr?.Description}");
```

---

## 🔒 Security - Plugin Whitelisting

```csharp
// Niebezpieczne: zaladuj KAŻDĄ DLL
var loader = new PluginLoader();
var plugins = loader.LoadPlugins("C:\\untrusted");  // ❌

// Bezpieczne: whitelist znanych pluginów
public class SecurePluginLoader
{
    private static readonly HashSet<string> AllowedPlugins = new()
    {
        "Calculator.dll",
        "Reporter.dll",
        "Exporter.dll"
    };
    
    public IPlugin LoadPlugin(string dllPath)
    {
        var fileName = Path.GetFileName(dllPath);
        
        if (!AllowedPlugins.Contains(fileName))
            throw new SecurityException($"Plugin {fileName} not in whitelist");
        
        // Verify signature/hash/manifest before loading
        if (!VerifyPluginSignature(dllPath))
            throw new SecurityException($"Plugin {fileName} signature invalid");
        
        var asm = Assembly.LoadFrom(dllPath);
        // ... rest of loading
    }
    
    private bool VerifyPluginSignature(string dllPath)
    {
        // To tylko szkic - w produkcji weryfikuj podpis/hash poza ścieżką
        // kontrolowaną przez użytkownika.
        return File.Exists(dllPath);
    }
}
```

Usunięcie obiektu z dictionary nie rozładowuje assembly. Do unload potrzebujesz
collectible `AssemblyLoadContext`, usunięcia wszystkich referencji do typów,
instancji i delegat oraz oczekiwania na garbage collector. Pluginy powinny mieć
jawny lifecycle (`Initialize`, `Execute`, `Dispose/Shutdown`) i timeout dla
operacji zamykających.

---

## 🧩 Plugin Lifecycle Management

```csharp
public interface IPlugin
{
    string Name { get; }
    void Initialize();
    void Execute();
    void Cleanup();
}

public class PluginManager
{
    private Dictionary<string, IPlugin> _loadedPlugins = new();
    
    public void LoadPlugin(string dllPath)
    {
        try
        {
            var asm = Assembly.LoadFrom(dllPath);
            var pluginType = asm.GetTypes()
                .FirstOrDefault(t => typeof(IPlugin).IsAssignableFrom(t));
            
            if (pluginType == null)
                throw new InvalidOperationException("No IPlugin implementation found");
            
            var plugin = (IPlugin)Activator.CreateInstance(pluginType);
            plugin.Initialize();
            
            _loadedPlugins[plugin.Name] = plugin;
            Console.WriteLine($"✓ Plugin loaded: {plugin.Name}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"✗ Error: {ex.Message}");
        }
    }
    
    public void ExecutePlugin(string pluginName)
    {
        if (_loadedPlugins.TryGetValue(pluginName, out var plugin))
        {
            plugin.Execute();
        }
        else
        {
            Console.WriteLine($"Plugin not found: {pluginName}");
        }
    }
    
    public void UnloadPlugin(string pluginName)
    {
        if (_loadedPlugins.TryGetValue(pluginName, out var plugin))
        {
            plugin.Cleanup();
            _loadedPlugins.Remove(pluginName);
            Console.WriteLine($"✓ Plugin unloaded: {pluginName}");
        }
    }
    
    public void UnloadAll()
    {
        foreach (var plugin in _loadedPlugins.Values)
            plugin.Cleanup();
        
        _loadedPlugins.Clear();
    }
}
```

---

## 🔗 Dependency Injection in Plugins

```csharp
// Wstrzykuj zależności do pluginów

public interface ILogger { void Log(string msg); }
public interface IDatabase { void Query(string sql); }

public class PluginContext
{
    public ILogger Logger { get; }
    public IDatabase Database { get; }
    
    public PluginContext(ILogger logger, IDatabase db)
    {
        Logger = logger;
        Database = db;
    }
}

public interface IPlugin
{
    void Initialize(PluginContext context);
    void Execute();
}

public class SmartPlugin : IPlugin
{
    private ILogger? _logger;
    private IDatabase? _database;
    
    public void Initialize(PluginContext context)
    {
        _logger = context.Logger;
        _database = context.Database;
    }
    
    public void Execute()
    {
        _logger?.Log("Plugin executing...");
        _database?.Query("SELECT * FROM users");
    }
}

// Użycie
var context = new PluginContext(new ConsoleLogger(), new SqlDatabase());
var plugin = new SmartPlugin();
plugin.Initialize(context);
plugin.Execute();
```

---

## 📚 Summary

**Plugin System:**

- **LoadFrom** - zaladuj DLL z ścieżki
- **GetTypes()** - odkryj dostępne typy
- **IsAssignableFrom** - sprawdź czy typ implementuje interfejs
- **Activator** - utwórz instancję dynamicznie
- **Attributes** - przechowuj metadane
- **Whitelist** - bezpieczeństwo
- **Lifecycle** - Initialize, Execute, Cleanup

---

## 🎯 Następny Temat

Temat 9: Expression Trees & Dynamic - Building expressions, dynamic keyword, performance
