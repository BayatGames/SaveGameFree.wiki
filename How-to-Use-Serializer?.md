We want to learn how to use a serializer in Save Game Free.

So we are going to use the built-in serializers and let you know how to use them in your games.

## Getting Started
It is too easy you just need to choose one of the below ways:

1. Include the Serialization method information in the Initialization section such as `Saver.Initialize();`
2. Or include them in the Saving `Saver.Save()` and loading `Saver.Load()` functionally in your game.

### XML Serialization
```csharp
Saver.Initialize ( FormatType.XML );
```

Or

```csharp
// Save
Saver.Save ( myData,"myData", new XmlSerializer () );

// Load
Saver.Load ( "myData", new XmlSerializer () );
```

**Note**: Make sure to include `using SaveGameFree.Serializers;` at top of your script if you are using Save and Load serializer.

### JSON Serialization
```csharp
Saver.Initialize ( FormatType.JSON );
```

Or

```csharp
// Save
Saver.Save ( myData,"myData", new JsonSerializer () );

// Load
Saver.Load ( "myData", new JsonSerializer () );
```

**Note**: Make sure to include `using SaveGameFree.Serializers;` at top of your script if you are using Save and Load serializer.

### Binary Serialization
```csharp
Saver.Initialize ( FormatType.Binary );
```

Or

```csharp
// Save
Saver.Save ( myData,"myData", new BinarySerializer () );

// Load
Saver.Load ( "myData", new BinarySerializer () );
```

**Note**: Make sure to include `using SaveGameFree.Serializers;` at top of your script if you are using Save and Load serializer.