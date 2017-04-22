Hi welcome to Save Game Free Examples.

Here we just say examples and you done them.

If you need an extra example just send me an email or join me on chat channels:

Email: hasanbayat1393@gmail.com

Facebook: [EmpireAssets Page](https://www.facebook.com/EmpireAssets-277386306024083/)

Google Group: [EmpireAssets Google Group](https://groups.google.com/forum/#!forum/empireassets)

Google+: [+EmpireAssets](https://plus.google.com/communities/108974587311747022650)

Gitter: [EmpireAssets Room](https://gitter.im/EmpireAssets/Lobby)

Slack: [EmpireAssets Slack](https://empireassets.slack.com/)

## How to create level system?
Now we want to know how to create a level system with Save Game Free.

First of all we need to create some objects that implement our levels structures, so create a new script called **Level**, copy the below code in it:

Level.cs
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public struct Level
{

	public int id;

	public Level ( int id )
	{
		this.id = id;
	}

}
```
Then create a new script called **Data** and put below script in it:

Data.cs
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using SaveGameFree;

[System.Serializable]
public class Data
{

	public Level [] levels;
	public bool isGameStartedForFirstTime = false;

}
```
Now we have our Game Data that contains levels collection and a boolean to see is game started for first time or not.

Now create a new script called **GameManager** and put below script in it:

GameManager.cs
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using SaveGameFree;

public class GameManager : MonoBehaviour
{

	public const string SAVE_FILE_NAME = "gameData";
	public const int LEVELS_COUNT = 10;

	public static Data GameData = new Data ();

	void Awake ()
	{
		Initialize ();
	}

	/// <summary>
	/// Call it when your game starts.
	/// </summary>
	public static void Initialize ()
	{

		// Initializing Save Game Free with default settings.
		Saver.InitializeDefault ();

		LoadData ();

		// Initialize game for first time.
		if ( !GameData.isGameStartedForFirstTime )
		{
			GameData.isGameStartedForFirstTime = true;
			GameData.levels = new Level[LEVELS_COUNT];
			for ( int i = 0; i < LEVELS_COUNT; i++ )
			{
				GameData.levels [ i ] = new Level ( i, false, false );
			}
			SaveData ();
		}
	}

	/// <summary>
	/// Call it when any of your levels get completed.
	/// </summary>
	/// <param name="id">Level ID.</param>
	public static void OnLevelDone ( int id )
	{
		// Complete the done level
		CompleteLevel ( id );

		// Unlock the next level
		UnlockLevel ( id + 1 );

		// Then save game data.
		SaveData ();
	}

	/// <summary>
	/// Marks a level as completed.
	/// </summary>
	/// <param name="level">Level ID.</param>
	public static void CompleteLevel ( int level )
	{
		if ( GameData.levels.Length > level )
		{
			GameData.levels [ level ].completed = true;
		}
	}

	/// <summary>
	/// Marks a level as unlocked
	/// </summary>
	/// <param name="level">Level ID.</param>
	public static void UnlockLevel ( int level )
	{
		if ( GameData.levels.Length > level )
		{
			GameData.levels [ level ].unlocked = true;
		}
	}

	/// <summary>
	/// Loads game data.
	/// </summary>
	public static void LoadData ()
	{
		GameData = Saver.Load<Data> ( SAVE_FILE_NAME );

		// It is a fixer
		if ( GameData == null )
		{
			GameData = new Data ();
		}
	}

	/// <summary>
	/// Saves game data.
	/// </summary>
	public static void SaveData ()
	{
		Saver.Save ( GameData, SAVE_FILE_NAME );
	}

}
```
Now as you can see we have a complete save functionally.

Back to your game and when any level gets completed call **OnLevelDone** from **GameManager** and all thing is done.

if you want to make your levels as list like `List<Level>` you should first implement the below example in your game then do it.

## How to Serialize List?
The Example.cs file that has a functionally same as your Manager Class:

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using SaveGameFree;

public class Example : MonoBehaviour
{

	// The File Name to Save, Note: We make it constant because we don't want anyone can change it.
	public const string GameDataFileName = "mainData";

	// The Main Data Class
	[Serializable]
	public class GameData
	{

		// The Fields to serialize
		public List<string> myList = new List<string> ();

	}

	// The Main Data Object
	public static GameData Data = new GameData ();

	/// <summary>
	/// Save the Game Data.
	/// </summary>
	public static void Save ()
	{
		Saver.Save ( Data, GameDataFileName );
	}

	/// <summary>
	/// Load the Game Data.
	/// </summary>
	public static void Load ()
	{
		Data = Saver.Load<GameData> ( GameDataFileName );
	}

}
```

Now when we try to save and then load data it doesn't load anything, but why?

It is because of the Unity JSON Serializer, Unity json does not supports lists and arrays in json so we use a better json library for serializing our data in json format so we have several choices:

[Json.NET](http://www.newtonsoft.com/json) I recommend it. Get it via [SaladLab/Json.Net.Unity3D](https://github.com/SaladLab/Json.Net.Unity3D) because the default Json.Net binary file (.dll) has issues for stripping and il2cpp, so download it from here.

[ServiceStack](https://servicestack.net/text) it is cool.

[Fastjson](http://www.codeproject.com/KB/IP/fastJSON.aspx) not bad.

[LitJSON](http://lbv.github.io/litjson/) no problem.

For more libraries visit [JSON](http://json.org/).

now we use the Json.NET for our example:

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEngine;

using Newtonsoft.Json;

using SaveGameFree;

/// <summary>
/// Our JSON.Net Serializer we want to use and serialize data.
/// You can share this Serializer with others for free or paid for Save Game Free.
/// </summary>
public class JsonNetSerializer : ISerializer
{
	
	#region ISerializer implementation

	// It called when the Save Game Free wants to save data
	public void Serialize ( object obj, string filePath )
	{
		string data = JsonConvert.SerializeObject ( obj );
		try
		{
			if ( !File.Exists ( filePath ) )
			{
				File.Create ( filePath );
			}
			else
			{
				File.WriteAllText ( filePath, data );
			}
		}
		catch ( Exception ex )
		{
			Debug.LogException ( ex );
		}
	}

	// It called when the Save Game Free wants to load data
	public T Deserialize<T> ( string filePath )
	{
		try
		{
			string fileContents = File.ReadAllText ( filePath );
			return JsonConvert.DeserializeObject<T> ( fileContents );
		}
		catch ( Exception ex )
		{
			Debug.LogException ( ex );
		}

		// Return the default state if we have errors.
		return default(T);
	}

	#endregion

}
```

Now we change our Example.cs script and add some additional things:

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using SaveGameFree;

public class Example : MonoBehaviour
{

	// The File Name to Save, Note: We make it constant because we don't want anyone can change it.
	public const string GameDataFileName = "mainData";

	// The Main Data Class
	[Serializable]
	public class GameData
	{

		// The Fields to serialize
		public List<string> myList = new List<string> ();

	}

	// The Main Data Object
	public static GameData Data = new GameData ();

	/// <summary>
	/// Save the Game Data.
	/// </summary>
	public static void Save ()
	{

		// Now we save our object using our serializer
		Saver.Save ( Data, GameDataFileName, new JsonNetSerializer () );
	}

	/// <summary>
	/// Load the Game Data.
	/// </summary>
	public static void Load ()
	{
		
		// Now we load our object using our serializer
		Data = Saver.Load<GameData> ( GameDataFileName, new JsonNetSerializer () );
	}

}
```

As you can see we added our serializer as a parameter to the Save Game Free.

Now we can serialize anything in JSON without any problem.

## How to Serialize Dictionary?
In C# dictionaries aren't serializable, for some reasons.

So Developers created a new class named `SerializableDictionary`.

You can find this class script in the below links:

[Finally, a serializable dictionary for Unity! (extracted from System.Collections.Generic)](https://forum.unity3d.com/threads/finally-a-serializable-dictionary-for-unity-extracted-from-system-collections-generic.335797/)

[SerializableDictionary](https://github.com/neuecc/SerializableDictionary)

[ObjectDictionary.cs](https://gist.github.com/efranford/4245574)

Now replace your dictionary object with one these classes:

```csharp
Dictionary<string, int> moneys;
// Replace with
SerializableDictionary<string, int> moneys;
```

Now you can serialize dictionaries as well as list.

## License
MIT @ Bayat :rocket:

Thanks.

Made with :heart: by Bayat