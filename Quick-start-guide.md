### Prerequisites

Please ensure that you've added spoiwo dependency to you project, which can be configured via number of dependency management tools (including Ivy, Maven and SBT) or downloaded and added directly to your classpath. See [[here|https://search.maven.org/#artifactdetails%7Ccom.norbitltd%7Cspoiwo%7C1.0.3%7Cjar]] for more details.

### Hello World example

    01: import com.norbitltd.spoiwo.model.{Row, Sheet}
    02: import com.norbitltd.spoiwo.natures.xlsx.Model2XlsxConversions._
    03: 
    04: object HelloWorld {
    05: 
    06: def main(args: Array[String]) {
    07:    val helloWorldSheet = Sheet(name = "Hello Sheet",
    08:      row = Row().withCellValues("Hello World!")
    09:    )
    10:    helloWorldSheet.saveAsXlsx("C:\\Reports\\hello_world.xlsx")
    11:  }
    12: }

This example shows how to generate the simplest imaginable workbook, with one sheet having a single row, which has the 'Hello World!' value in the first column. 

In 