In this tutorial you learn how to create your custom serializer for SaveGameFree.

## Getting Started
Get SaveGameFree:

* [Download](https://github.com/EmpireAssets/SaveGameFree/archive/master.zip) its source code this repository or clone it.

* Get it from [Asset Store](https://www.assetstore.unity3d.com/#!/content/81519) as packaged content.

## Let's Script.

Now, go to unity and right click in your project panel create a new c# script with JSONNetSerializer and open it.

Then download **JSON.Net** form [here](http://www.newtonsoft.com/json) (but it is better to [use SaladLab](https://github.com/SaladLab/Json.Net.Unity3D)). because it is our best JSON serializer.

Back to unity and create a folder named "**Plugins**" and import the JSON.Net DLL file in there.

Back to your C# Script (JSONNetSerializer) and put the following code in it:

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.IO;
using System.Text;
using UnityEngine;

using Newtonsoft.Json;

namespace SaveGameFree.Serializers
{

	/// <summary>
	/// Json Serialization for Save Game Pro. (Uses Json.Net)
	/// See here for more information: http://www.newtonsoft.com/json
	/// </summary>
	public class JsonNetSerializer : ISerializer
	{
		
		#region ISerializer implementation

		/// <summary>
		/// Serialize the specified object to specified file path.
		/// </summary>
		/// <param name="obj">Object.</param>
		/// <param name="filePath">File path.</param>
		public void Serialize ( object obj, string filePath )
		{
			string data = JsonConvert.SerializeObject ( obj, Formatting.None );
			try
			{
				if ( !File.Exists ( filePath ) )
				{
					File.Create ( filePath );
				}
				else
				{
					byte [] bytes = Encoding.UTF8.GetBytes ( data );
					data = Convert.ToBase64String ( bytes );
					File.WriteAllText ( filePath, data );
				}
			}
			catch ( Exception ex )
			{
				Debug.LogException ( ex );
			}
		}

		/// <summary>
		/// Deserialize object from the specified filePath.
		/// </summary>
		/// <param name="filePath">File path.</param>
		public T Deserialize<T> ( string filePath ) where T : new()
		{
			try
			{
				string fileContents = File.ReadAllText ( filePath );
				byte [] bytes = Convert.FromBase64String ( fileContents );
				fileContents = Encoding.UTF8.GetString ( bytes );
				return JsonConvert.DeserializeObject<T> ( fileContents );
			}
			catch ( Exception ex )
			{
				Debug.LogException ( ex );
			}
			return new T ();
		}

		#endregion

	}

}
```

All done. now you have a custom serializer.

Don't forgot to write a review for it.

## API

### Serialize(object obj, string filePath)
Arguments:

1. **obj** (object): The Object to serialize it.
2. **filePath** (string): The File Path we should serialize game data to it.

**Description**: This method will serializes the object instance to the given file name. it called when the SaveGameFree wants to save the game data.

### Deserialize(string filePath)
Arguments:

1. **filePath** (string): The File Path that we should deserialize the game data from that.

**Description**: This method will deserializes the game data from the given file name. it called when the SaveGameFree wants to load the game data.

(The JSON.Net Serializer is included in SaveGamePro)