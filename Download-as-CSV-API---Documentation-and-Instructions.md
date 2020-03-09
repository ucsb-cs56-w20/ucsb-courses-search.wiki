ucsb-courses-search features a generalized API able to download most search results as a CSV.

To use the API, have this as the base: 
# http://localhost:8080/CSVDownload?

### Example input:
http://localhost:8080/CSVDownload?subjectArea=CMPSC&quarter=20202&courseLevel=L <br />

### Expected output: CMPSC-L-20202.csv

| "quarter" | "courseId"      | "title"              | "type"    | "lectureInstructor" | "sectionInstructor" | "days"    | "beginTime" | "endTime" |
|-----------|-----------------|----------------------|-----------|---------------------|---------------------|-----------|-------------|-----------|
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Lecture" | "MIRZA D"           | "MIRZA D"           | "M W    " | "08:00"     | "09:15"   |
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Section" | "MIRZA D"           | ""                  | "M      " | "11:00"     | "11:50"   |
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Section" | "MIRZA D"           | ""                  | "M      " | "12:00"     | "12:50"   |
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Section" | "MIRZA D"           | ""                  | "M      " | "13:00"     | "13:50"   |
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Section" | "MIRZA D"           | ""                  | "M      " | "14:00"     | "14:50"   |
| "20202"   | "CMPSC     8  " | "INTRO TO COMP SCI"  | "Section" | "MIRZA D"           | ""                  | "M      " | "10:00"     | "10:50"   |
| "20202"   | "CMPSC    16  " | "PROBLEM SOLVING I"  | "Lecture" | "NICHOLS L H"       | "NICHOLS L H"       | "M W    " | "11:00"     | "12:15"   |
| "20202"   | "CMPSC    16  " | "PROBLEM SOLVING I"  | "Section" | "NICHOLS L H"       | ""                  | "M      " | "15:00"     | "15:50"   |
| "20202"   | "CMPSC    16  " | "PROBLEM SOLVING I"  | "Section" | "NICHOLS L H"       | ""                  | "M      " | "16:00"     | "16:50"   |
| "20202"   | "CMPSC    16  " | "PROBLEM SOLVING I"  | "Section" | "NICHOLS L H"       | ""                  | "M      " | "17:00"     | "17:50"   |
| "20202"   | "CMPSC    16  " | "PROBLEM SOLVING I"  | "Section" | "NICHOLS L H"       | ""                  | "M      " | "18:00"     | "18:50"   |
| "20202"   | "CMPSC    24  " | "PROBLEM SOLVING II" | "Lecture" | "MIRZA D"           | "MIRZA D"           | " T R   " | "09:30"     | "10:45"   |
| "20202"   | "CMPSC    24  " | "PROBLEM SOLVING II" | "Section" | "MIRZA D"           | ""                  | "  W    " | "09:00"     | "09:50"   |
| "20202"   | "CMPSC    24  " | "PROBLEM SOLVING II" | "Section" | "MIRZA D"           | ""                  | "  W    " | "10:00"     | "10:50"   |
| "20202"   | "CMPSC    24  " | "PROBLEM SOLVING II" | "Section" | "MIRZA D"           | ""                  | "  W    " | "11:00"     | "11:50"   |
| "20202"   | "CMPSC    24  " | "PROBLEM SOLVING II" | "Section" | "MIRZA D"           | ""                  | "  W    " | "12:00"     | "12:50"   |
| "20202"   | "CMPSC    32  " | "OBJ ORIENT DESIGN"  | "Lecture" | ""                  | ""                  | " T R   " | "09:30"     | "10:45"   |
| "20202"   | "CMPSC    32  " | "OBJ ORIENT DESIGN"  | "Section" | ""                  | ""                  | "   R   " | "15:00"     | "15:50"   |
| "20202"   | "CMPSC    32  " | "OBJ ORIENT DESIGN"  | "Section" | ""                  | ""                  | "   R   " | "16:00"     | "16:50"   |
| "20202"   | "CMPSC    32  " | "OBJ ORIENT DESIGN"  | "Section" | ""                  | ""                  | "   R   " | "17:00"     | "17:50"   |
| "20202"   | "CMPSC    32  " | "OBJ ORIENT DESIGN"  | "Section" | ""                  | ""                  | "   R   " | "18:00"     | "18:50"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Lecture" | "CONRAD P T"        | "CONRAD P T"        | " T R   " | "17:00"     | "18:15"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Section" | "CONRAD P T"        | ""                  | "M      " | "14:00"     | "14:50"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Section" | "CONRAD P T"        | ""                  | "M      " | "15:00"     | "15:50"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Lecture" | "CONRAD P T"        | "CONRAD P T"        | " T R   " | "15:30"     | "16:45"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Section" | "CONRAD P T"        | ""                  | "M      " | "12:00"     | "12:50"   |
| "20202"   | "CMPSC    48  " | "COMP SCI PROJECT"   | "Section" | "CONRAD P T"        | ""                  | "M      " | "13:00"     | "13:50"   |


## The CSV download must always include a quarter parameter, so make sure to add “quarter =____” to the end of the link (unless a multiquarter search is being done, in which case "beginQ = ____ &endQ =____" is used instead).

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
         * “instructor=____ &beginQ =___ &endQ =___”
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

