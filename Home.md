Welcome to the Save Game Free wiki!

Here you will learn how to use the save game free in your awesome games.

## Features

The below features made Save Game Free excellent:

- Cross Platform (Windows, Linux, Mac OS X, Android, iOS, tvOS, SamsungTV, WebGL, ...)
- Auto Save
- Web Support
- Encryption
- Easy to Use
- Simple but Powerful yet

## Getting Started

Here is a simple usage of Save Game Free:

```csharp
SaveGame.Save<int> ( "score", score );
```

and the full is:

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using BayatGames.SaveGameFree;

public class SimpleUsage : MonoBehaviour {

	public int score;

	void OnApplicationQuit () {

		SaveGame.Save<int> ( "score", score );

	}

}
```

## Resources

[:book: Read the API Documentation](https://github.com/BayatGames/SaveGameFree/wiki/API)

[:book: Examples](https://github.com/BayatGames/SaveGameFree/wiki/Examples)

[:sparkles: Write Review](https://www.assetstore.unity3d.com/#!/content/81519)

[:fire: Community Thread](https://forum.unity3d.com/threads/released-empireassets-save-game-free.457658/)

[:heart: Contribute to us](https://github.com/BayatGames/SaveGameFree/blob/master/CONTRIBUTING.md)

[:rocket: Add your Game to our Showcase](https://github.com/BayatGames/SaveGameFree/wiki/Showcase)

## License

MIT @ [Bayat Games](https://github.com/BayatGames)

Made with :heart: by [Bayat Games](https://github.com/BayatGames)