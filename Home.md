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

## I Have Issues where to say them?
Easily go to [Github Issues](https://github.com/EmpireAssets/SaveGameFree/issues) and file your issue.

## I Need Custom Serializer
If you need a custom serializer go [here](https://github.com/EmpireAssets/SaveGameFree/wiki/How-to-Create-Custom-Serializer%3F).

Have a good day!