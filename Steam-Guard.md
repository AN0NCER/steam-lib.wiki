To use the **Steam Guard** functions, we need to read the **session** `(linker.LinkedAccount)` file `"accountName.maFile"` we wrote in this [**STEP**](https://github.com/AN0NCER/steam-lib/wiki#example-2).

> ```cs
> string sgFile = JsonConvert.SerializeObject(linker.LinkedAccount, Formatting.Indented);
>
> //linker.LinkedAccount.AccountName -- return string name account
> //File extension optional ".maFile"
> string fileName = linker.LinkedAccount.AccountName + ".maFile";
> File.WriteAllText(fileName, sgFile);
> ```

## Load Session

We will use [**Newtonsoft.Json**](https://github.com/JamesNK/Newtonsoft.Json) to turn from text into class **`SteamGuardAccount`**

```cs

//Read all Text File
string content = File.ReadAllText(fileName);

//Deserialize content from file
SteamGuardAccount Guard = JsonConvert.DeserializeObject<SteamGuardAccount>(content);

```

> The **``SteamGuardAccount``** class is used to work with **Steam Guard**. All further actions will be performed in this class.

# List Functions