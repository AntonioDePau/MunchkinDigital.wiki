# Changing the game's language
Although English is the only available language for Early Access, there are other languages that can be displayed in-game by setting the corresponding hexadecimal (or decimal) value for the following registry key:
_\HKEY_CURRENT_USER\SOFTWARE\Dire Wolf Digital\Munchkin\SavedLocale_h2388595624_

# List of languages and values

| Language      | Hex value     | Decimal value |
| ------------- | ------------- | ------------- |
| ENG           | 00            | 0             |
|               | 01            | 1             |
|               | 02            | 2             |
|               | 03            | 3             |
| GER           | 04            | 4             |
|               | 05            | 5             |
|               | 06            | 6             |
| SPA           | 07            | 7             |
|               | 08            | 8             |
| FRE           | 09            | 9             |
|               | 0a            | 10            |
| ITA           | 0b            | 11            |
|               | 0c            | 12            |
|               | 0d            | 13            |
|               | 0e            | 14            |
| POL           | 0f            | 15            |
|               | 10            | 16            |
| RUS           | 11            | 17            |
|               | 12            | 18            |
|               | 13            | 19            |
|               | 14            | 20            |
|               | 15            | 21            |
| SCH           | 16            | 22            |
|               | 17            | 23            |
|               | 18            | 24            |
| JPN           | 19            | 25            |
| CZE           | 1a            | 26            |

# Notes
* Going to settings will revert the game back to ENG

# Specificities
## Online localization file
The game will fetch the localized content from internet every time it is launched.

There are multiple ways to prevent this.

### Editing the game.cfg file
1. Open the following file with a text editing tool:
```steamapps\common\Munchkin Digital\Munchkin_Data\game.cfg```
2. Remove or comment (# at the start of the line) the line that starts with:
```BroadcastingLocalizationURL```
3. Save the file

### Hosts file
adding the following line to the **hosts** file located in:
`C:\Windows\System32\drivers\etc\hosts`
```
127.0.0.1 munchkin.cdn.direwolfdigital.com
```
The above should prevent the localization file from being fetched while still allowing you to play online (for the moment).

A hosts file with this modification can be found [here](../blob/main/localisation/hosts).

## Local AssetBundle localization file
If the online localized content cannot be fetched (due to the above or an issue with the server), the game will instead get the localized text from the  Unity AssetBundle located here:

_steamapps\common\Munchkin Digital\Munchkin_Data\StreamingAssets\Localization\win\localization_

## Local DB localization file
If said file AssetBundle does not exist, the game will rely on its last fetched online/AssetBundle copy, located here:
_AppData\LocalLow\Dire Wolf Digital\Munchkin\LocalizationDB.db_

# Customising the game's text/localization
There are 2 ways to do this, at the moment:

## Custom Unity Asset Bundle
For this, you'll need to [prevent the game from pulling the localization data from the servers](#online-localization-file), and then:

1. Install Unity (2020.3.31f1, preferably) and start a new empty project.

2. Create the Editor/Localization folders in the Project's _Assets_ tree:
```
Assets
├── Editor
│   └── Localization
└── Scenes
```

3. In the _Assets/Editor/_ folder, create a new **C# Script** file named **Bundler** with the following content:
```
using UnityEditor;
using System.IO;

public class CreateAssetBundles
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/AssetBundles";
        if(!Directory.Exists(assetBundleDirectory))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }
        BuildPipeline.BuildAssetBundles(assetBundleDirectory, 
                                        BuildAssetBundleOptions.None, 
                                        BuildTarget.StandaloneWindows);
    }
}
```

4. Add the localization text file(s) with txt format in _Assets/Editor/Localization_:
```
Assets
└── Editor
    ├── Bundler
    └── Localization
        ├── cs_CZ.txt
        ├── de_DE.txt
        ├── en_US.txt
        ├── es_ES.txt
        ├── fr_FR.txt
        ├── it_IT.txt
        ├── ja_JP.txt
        ├── pl_PL.txt
        ├── ru_RU.txt
        └── zh_CN.txt
```
(in theory you only need one text file)
The text files contain the key of the strings and the value of the string, separated by an equal sign (=) and each string on a different line:
```
key1=text 1
key2=text 2
key3=text 3
```

5. For each text file, click on them in order to open the Inspector panel on the right and locate the **Asset Labels** section.
Create a new (or select the existing) AssetBundle called "localization" (leave the second box empty)

6. Right-click on any folder or file in your Unity project and click on **Build AssetBundles**

7. There should now be a (new) **AssetBundles** folder in your Assets tree containing files including **localization**:
```
Assets
└── AssetBundles
    └── localization
```

8. Right-click on **localization** and click on **Show in Explorer**

9. The folder containing this AssetBundle file should now have opened, select the **localization** file and copy it

10. Paste it in this folder (replace the existing file, you can make a backup of it first if you want):

`steamapps\common\Munchkin Digital\Munchkin_Data\StreamingAssets\Localization\win`

Steps **2** to **5** (included) should be performed automatically by manually pasting the content of [this directory](../tree/main/localisation/Assets) within the **Assets** folder in your project's directory.

## Custom DB file
For this you need to get the LocalizationDB.db file populated once and then [prevent the game from overwriting it](#online-localization-file). You can then load the .db file as an SQL database and make the necessary changes.

I suggest using this website: https://extendsclass.com/sqlite-browser.html

Once you've loaded the database, you can select the **Lookup** table (which contains the keys and values for the game's text strings) and export the whole table in CSV format.

The exported file can then easily be read as plain text or in _MS Excel/Google Spreadsheet_.

When you're done updating the table, go back to the website, empty the **Lookup** table with the following query:

`DELETE FROM 'Lookup'`

And you can now import your updated CSV.

After that, save the new database file and use it to replace the old one here:

_AppData\LocalLow\Dire Wolf Digital\Munchkin\LocalizationDB.db_

# Proof of concept
Here's a screenshot of partial TUR localization done with the custom AssetBundle method:
![](https://i.imgur.com/qlrdH8P.png)

# TSV Exports
I have generated TSV exports of all languages for convenience, which can be found [here](../tree/main/localization/tsv).