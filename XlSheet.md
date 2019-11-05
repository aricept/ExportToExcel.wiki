# XlSheet
The `XlSheet` class holds the data the exporter uses to create a spreadsheet in the report. It contains three constructors, two public properties, and one public method.

## Constructors
### `XlSheet()`
Creates an empty object. The `Name` property may be set manually, and data added using the `Data` method below.

### `XlSheet(IEnumerable<object>)`
Creates an object with the given data, with no name. If not set manually, one is generated based on the underlying type of objects passed in.

### `XlSheet(string name, IEnumerable<object>)`
Creates fully implemented sheet, with user-defined name and provided data.

## Properties
### `string Name`
The name that will be applied to the spreadsheet tab. If not supplied, this will be generated based on the base type of the supplied data using reflection.

### `Type Type`
The base type of the data supplied to the spreadsheet. Readonly.

## Methods
### `IEnumerable<object> Data()`
Retrieves the current list of data stored in the XlSheet.

### `void Data(IEnumerable<object> newData)`
Adds the given data to the existing data.