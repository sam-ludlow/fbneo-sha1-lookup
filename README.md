# FBNeo SHA1 Lookup
FBNeo does not carry SHA1 for the ROMs, here they are.

Updated periodically.

Row for each `rom` where there is a `crc` and nothing in `merge`. Tab delimited everything is lower case.

|Columns|
|:----|
|System Name|
|Game Name|
|ROM Filename|
|ROM Size|
|ROM CRC32|
|SHA1|

```
SELECT [datafile].[name], [machine].[name], [rom].[name], [rom].[size], [rom].[crc], [rom].[sha1]
FROM [datafile] INNER JOIN [machine] ON [datafile].[datafile_id] = [machine].[datafile_id] INNER JOIN [rom] ON [machine].[machine_id] = [rom].[machine_id]
WHERE ([rom].[crc] IS NOT NULL AND [rom].[merge] IS NULL)
ORDER BY [datafile].[name], [machine].[name], [rom].[name];
```

Cheers
Sam
