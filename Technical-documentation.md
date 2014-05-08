### 1. Model

In Spoiwo **model** is a format/type agnostic representation of the workbook (multiple spreadsheets), which is defined as number of scala classes (primarily case classes) and enums. The table below provides the overview of the available model classes and enums: 

| Name | Type | Description | 
|------|------|-------------|
| `Cell` | case class | Represents spreadsheet cell with it's own value, style and properties. Similar to `org.apache.poi.ss.usermodel.Cell` though to represent cell of a particular type we use sealed case classes instead of type parameter. | 
| `CellBorders` | case class | TODO | 
| `CellDataFormat` | case class | TODO | 
| `CellStyle` | case class | TODO | 
| `Color` | case class | TODO | 
| `Column` | case class | TODO | 
| `Font` | case class | TODO | 
| `Footer` | case class | TODO | 
| `Header` | case class | TODO | 
| `Height` | case class | TODO | 
| `Margins` | case class | TODO | 
| `PaneAction` | case class | TODO | 
| `PrintSetup` | case class | TODO | 
| `Range` | case class | TODO | 
| `Row` | case class | TODO | 
| `Sheet` | case class | TODO | 
| `SheetProperties` | case class | Represents a set of sheet-related properties and flags (this class have been implemented primarily as a workaround over the constraint of case classes allowed only 22-attributes. In Apache POI related properties can be found in the `org.apache.poi.ss.usermodel.Sheet` | 
| `Width` | case class | TODO | 
| `Workbook` | case class | TODO | 

### 2. Natures

In Spoiwo **nature** is a reference to the format/type into which the given spreadsheet model can be converted. The nature can be unidirectional (only one way conversion, either model -> format or format -> model) or bidirectional (conversion both ways). 

At the moment SPOIWO supports the following natures unidirectionally: 
* XLSX (for model -> xlsx conversion)
* CSV (for model -> csv conversion)

The initial reason for decoupling natures from model is to give users flexibility to choose which conversions they want to apply for the particular spreadsheet model. 

Each nature should allow use to implement the conversion to the expected element object (i.e. `String` for csv, `XSSFWorkbook` for xlsx, `scala.xml.Node` for html) in the form of `convertAs{format}` method as well as the ability to store the content in the expected file format `saveAs{format}` for both a single `Sheet` and a whole `Workbook`. In both cases the `implicit` class should be provided to allow users for dynamic import of the offered conversions. Please see [[here|https://github.com/norbert-radyk/spoiwo/blob/master/src/main/scala/com/norbitltd/spoiwo/natures/csv/Model2CsvConversions.scala]] for the example of nature implementation

*Please note: Although at the moment Spoiwo is strongly related to POI (as it's main functional offering) and therefore shipped with the POI conversion dependency in as single jar, we can foresee that in the future core model is going to be separated from its natures (and provided in the separate jars) which will allow for much more flexibility.*

### 3. Model conversions coverage matrix

| Class name | Attribute name | Model -> XLSX | Model -> CSV |
|------|------|-------------|----------|
| SOON | TO | BE | HERE |