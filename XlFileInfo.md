# XlFileInfo
This class hold information related to the creation, transfer, and output of the final spreadsheet. It contains four constructors and public properties.

## Constructors
### `XlFileInfo(string source, string name, string backup)`
Creates file from template, to be saved and backed up.

`string source`: a string representing the template source, which may be an AppSettings key, a virtual path, or an absolute path to the template file. If one cannot be found, will create a blank template using reflection. 

`string name`: the filename to use when saving/downloading the spreadsheet.

`string backup`: the directory in which to save a backup copy of the spreadsheet. This may be an AppSettings key, a virtual path, or an absolute path.

### `XlFileInfo(string source, string name, XlSaveMethod method = XlSaveMethod.Local)`
Creates a file from template, which may be saved or downloaded.

`string source`: a string representing the template source, which may be an AppSettings key, a virtual path, or an absolute path to the template file. If one cannot be found, will create a blank template using reflection. 

`string name`: the filename to use when saving/downloading the spreadsheet.

`XlSaveMethod method`: an `enum` choosing if saving the file locally or if it will be downloaded. Options are `XlSaveMethod.Local` and `XlSaveMethod.Download`.

### `XlFileInfo(string name, string directory, IEnumerable<XlSheet> data)`
Creates blank file, using reflection to determine spreadsheet tab name and headers.

`string name`: the filename to use when saving/downloading the spreadsheet.

`string directory`: the directory into which to save the file.

`IEnumerable<XlSheet> data`: the spreadsheet data used to create the report.

### `XlFileInfo(string name, IEnumerable<XlSheet> data, XlSaveMethod method = XlSaveMethod.Local)`
Creates blank file, using reflection to determine spreadsheet tab name and headers; file may be saved or downloaded, no alternate backup location.

## Properties
### `IXlSource FileSource`
Composes the file source to determine if a file template is present or if a blank one needs to be created. Holds the `Load()` method for loading the template from file, or creating it and loading from memory for a blank source.

### `string FileName`
The name to use when saving, downloading, or backing up the report.

### `string BackupPath`
Absolute path to the backup directory.

### `IXlOutPut Output`
Composes the file output, contains the `Save()` method for saving/backing up the file.

*Note:* the `FileSource` and `Output` properties should never have to be set manually. The appropriate options are chosen based on the constructor used.