ucsb-courses-search features a generalized API able to download most search results as a CSV.

To use the API, have this as the base: 
# http://localhost:8080/CSVDownload?

### Example input:
http://localhost:8080/CSVDownload?subjectArea=CMPSC&quarter=20202&courseLevel=L <br />

### Expected output: CMPSC-L-20202.csv

[![csvimg.png](https://i.postimg.cc/5tTpB6Cf/csvimg.png)](https://postimg.cc/Jy3bm7xF)

## The CSV download must always include a quarter parameter, so make sure to add “quarter=____” to the end of the link. (unless a multiquarter search is being done, in which case "beginQ=___&endQ=____" is used in stead).

### To separate parameters, put a “&” between the parameters (e.g. subjectCode=CMPSC&quarter=20202)


Include the desired parameters: <br />
   * Subject Area/Department:
      * “subjectArea=_____”
      * Ex:
         * CMPSC - Computer Science
         * ANTH  ​- Anthropology
         * ART   - Art
         * ARTHI - Art History
   * Course Level:
      * “courseLevel=_____”
      * Ex.
         * L - Undergrad-Lower Division
         * S - Undergrad-Upper Division
         * U - Undergrad-All
         * G - Graduate
   * Instructor:
      * Basic/Specific Search:
         * “instructor=_____”
      * Multiquarter Search: (**this functionality is not as well tested**)
         * “instructor=____&beginQ=___&endQ=___”
   * Course Id:
      * JSON look up on the page doesn’t work at the moment and neither does the CSV download
   * College:
      * “college=____”
      * Ex.
        * ENGR - College of Engineering
        * CRST - College of Creative Studies
        * L&S- College of Letters and Science
   * GE Area:
      * “areas=____”
      * Ex.
        * A1
        * A2
        * B
        * C

