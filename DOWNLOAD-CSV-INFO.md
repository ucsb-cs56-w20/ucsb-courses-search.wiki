To use the API, have this as the base http://localhost:8080/CSVDownload?:

1. Include the desired parameters: <br />
   * Subject Area/Department:
      * “subjectCode=_____”
      * Ex:
         * CMPSC - Computer Science
         * ANTH  ​- Anthropology
         * ART   - Art
         * ARTHI - Art History
   * Course Level:
      * “objLevelCode=_____”
      * Ex.
         * L - Undergrad-Lower Division
         * S - Undergrad-Upper Division
         * U - Undergrad-All
         * G - Graduate
   * Instructor:
      * Basic/Specific Search:
         * “instructor=_____”
      * Multiquarter Search:
         * “instructor=____&beginQ=___&endQ=___”
   * Course Id:
      * JSON look up on the page doesn’t work at the moment and neither does the CSV download
   * College:
      * “college=____”
      * Ex.
        * ENGR - College of Engineering
        * CRST - College of Creative Studies
        * L%26S- College of Letters and Science
   * Area:
      * “areas=____”
      * Ex.
        * A1
        * A2
        * B
        * C

2. To separate parameters, put a “&” between the parameters (e.g. subjectCode=CMPSC&quarter=20202)
The CSV download must always include a quarter, so make sure to add “quarter=____” to the end of the
link.

Example input:
http://localhost:8080/CSVDownload?subjectArea=CMPSC&quarter=20202&courseLevel=L <br />
Expected output: CMPSC-L-20202.csv

[![csvimg.png](https://i.postimg.cc/5tTpB6Cf/csvimg.png)](https://postimg.cc/Jy3bm7xF)


