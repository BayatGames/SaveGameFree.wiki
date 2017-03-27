Hi welcome to Save Game Free Examples.

Here we just say examples and you done them.

If you need an extra example just send me an email or join me on chat channels:

Email: [hasanbayat1393@gmail.com](mailto:hasanbayat1393@gmail.com?Subjcet="I Need an example")

Facebook: [EmpireAssets Page](https://www.facebook.com/EmpireAssets-277386306024083/)

Google Group: [EmpireAssets Google Group](https://groups.google.com/forum/#!forum/empireassets)

Google+: [+EmpireAssets](https://plus.google.com/communities/108974587311747022650)

Gitter: [EmpireAssets Room](https://gitter.im/EmpireAssets/Lobby)

Slack: [EmpireAssets Slack](https://empireassets.slack.com/)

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

[Json.NET](http://www.newtonsoft.com/json) I recommend it.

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
		string data = JsonConvert.SerializeObject ( product );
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