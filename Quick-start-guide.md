### Prerequisites

Please ensure that you've added spoiwo dependency to you project, which can be configured via number of dependency management tools (including Ivy, Maven and SBT) or downloaded and added directly to your classpath. See [[here|https://search.maven.org/#artifactdetails%7Ccom.norbitltd%7Cspoiwo%7C1.0.3%7Cjar]] for more details.

### Hello World example

    import com.norbitltd.spoiwo.model.{Row, Sheet}
    import com.norbitltd.spoiwo.natures.xlsx.Model2XlsxConversions._

    object HelloWorld {
    
      def main(args: Array[String]) {
        val helloWorldSheet = Sheet(name = "Hello Sheet",
          row = Row().withCellValues("Hello World!")
        )
        helloWorldSheet.saveAsXlsx("C:\\Reports\\hello_world.xlsx")
      }
    }

This example shows how to generate the simplest imaginable workbook, with one sheet having a single row, which has the 'Hello World!' value in the first column. 

In 