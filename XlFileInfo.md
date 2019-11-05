# XlFileInfo
This class hold information related to the creation, transfer, and output of the final spreadsheet. It contains four constructors and public properties.

## Constructors
### `XlFileInfo(string source, string name, string backup)`
Creates file from template, to be saved and backed up.

`string source`: a string representing the template source, which may be an AppSettings key, a virtual path, or an absolute path to the template file. If one cannot be found, will create a blank template using reflection. 

`string name`: the filename to use when saving/downloading the spreadsheet.

`string backup`: the directory in which to save a backup copy of the spreadsheet. This may be an AppSettings key, a virtual path, or an absolute path.

### `XlFileInfo(string source, string name, XlSaveMethod method = XlSaveMethod.Local)
Creates a file from template, which may be saved or downloaded.

`string source`: a string representing the template source, which may be an AppSettings key, a virtual path, or an absolute path to the template file. If one cannot be found, will create a blank template using reflection. 

`string name`: the filename to use when saving/downloading the spreadsheet.

`XlSaveMethod method`: an `enum` choosing if saving the file locally or if it will be downloaded. Options are `XlSaveMethod.Local` and `XlSaveMethod.Download`.

### XlFileInfo(string name, string directory, IEnumerable<XlSheet> data)
Creates blank file, using reflection to determine spreadsheet tab name and headers.

`string name`: the filename to use when saving/downloading the spreadsheet.

`string directory`: the directory into which to save the file.

`IEnumerable<XlSheet> data`: the spreadsheet data used to create the report.