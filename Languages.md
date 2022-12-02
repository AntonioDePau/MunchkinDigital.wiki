## Changing the game's language
Although English is the only available language for Early Access, there are other languages that can be displayed in-game by setting the corresponding hexadecimal (or decimal) value for the following registry key:
_\HKEY_CURRENT_USER\SOFTWARE\Dire Wolf Digital\Munchkin\SavedLocale_h2388595624_

## List of languages and values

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

## Notes
* Going to settings will revert the game back to ENG

## Specificities
The game will fetch the localised content from internet every time it is launched.

At the moment the only ways around this are to:
* set up a firewall rule to block incoming TCP trafic for Munchkin.exe
* disable internet access on the machine

If the online localised content cannot be fetched (due to the above or an issue with the server), the game will instead get the localised text from the  Unity AssetBundle located here:

_steamapps\common\Munchkin Digital\Munchkin_Data\StreamingAssets\Localization\win\localization_

If said file AssetBundle does not exist, the game will rely on its last fetched online/AssetBundle copy, located here:
_AppData\LocalLow\Dire Wolf Digital\Munchkin\LocalizationDB.db_

## Customising the game's text/localisation
The "easiest" way to do this, at the moment, is to get the LocalizationDB.db file populate once and then set up a firewall rule to prevent it from being overwritten. You can then load the .db file as an SQL database and make the necessary changes.

I suggest using this website: https://extendsclass.com/sqlite-browser.html

Once you've loaded the database, you can select the **Lookup** table (which contains the keys and values for the game's text strings) and export the whole table in CSV format.

The exported file can then easily be read as plain text or in _MS Excel/Google Spreadsheet_.

When you're done updating the table, go back to the website, empty the **Lookup** table with the following query:

`DELETE FROM 'Lookup'`

And you can now import your updated CSV.

After that, save the new database file and use it to replace the old one here:

_AppData\LocalLow\Dire Wolf Digital\Munchkin\LocalizationDB.db_

## TSV Exports
I have generated TSV exports of all languages for convenience, which can be found [here](../MunchkinDigital/tree/main/localisation/tsv).