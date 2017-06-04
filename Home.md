Welcome to the Save Game Free wiki!
Here you will learn how to use the save game free in your unity games.
## Why should i use this?
The Save Game Free contains features that help you in the save and load process like:
- Simplicity
- Free to Use
- Easy to Use
- Powerful
- Fast
- Lightweight
- Custom Serializer

## How to start?
Easily in your script when your game gets initialized like (Manager e.g. GameManager):

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using SaveGameFree;

public class GameManager : MonoBehaviour
{

	public const string MY_GAME_DATA_FILE_NAME = "myGameData";

	[Serializable]
	public class MyGameData
	{
		public int score = 0;
		public string playerName = "";
	}

	public MyGameData myGameData;

	void Awake ()
	{
		Saver.OnSaved += Saver_OnSaved;
		Saver.OnLoaded += Saver_OnLoaded;

		Saver.InitializeDefault ();
		myGameData = Saver.Load<MyGameData> ( MY_GAME_DATA_FILE_NAME );
	}

	void Saver_OnLoaded ( object obj )
	{
		MyGameData myGameDataLocal = obj as MyGameData;
		Debug.LogFormat ( "Loaded Succescully: {0}", myGameDataLocal );
	}

	void Saver_OnSaved ( object obj )
	{
		MyGameData myGameDataLocal = obj as MyGameData;
		Debug.LogFormat ( "Saved Succescully: {0}", myGameDataLocal );
	}

}
```

## Tutorials
[How to Create Custom Serializer?](https://github.com/EmpireAssets/SaveGameFree/wiki/How-to-Create-Custom-Serializer%3F)

[How to Use Serializer?](https://github.com/EmpireAssets/SaveGameFree/wiki/How-to-Use-Serializer%3F)

[How to Create Level System?](https://github.com/EmpireAssets/SaveGameFree/wiki/Examples#how-to-create-level-system)

[How to Serialize List?](https://github.com/EmpireAssets/SaveGameFree/wiki/Examples#how-to-serialize-list)

[How to Serialize Dictionary?](https://github.com/EmpireAssets/SaveGameFree/wiki/Examples#how-to-serialize-dictionary)

## Resources
[:book: Issues](https://github.com/EmpireAssets/SaveGameFree/issues) and file your issue.

[:sparkles: Asset Store](https://www.assetstore.unity3d.com/#!/content/81519)

[:rocket: Itch.io](https://bayat.itch.io/save-game-free)

[:fire: Releases](https://github.com/EmpireAssets/SaveGameFree/releases)

[:checkered_flag: Development Board](https://trello.com/b/lg9h77j9/empireassets-packages)

## License
MIT @ [Bayat](https://github.com/EmpireWorld)

Made with :heart: by [Bayat](https://github.com/EmpireWorld)