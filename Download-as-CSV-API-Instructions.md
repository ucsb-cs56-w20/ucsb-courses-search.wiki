# How to use the Download as CSV API
ucsb-courses-search features a generalized API that can download most search results as a CSV.
Each of the downloaded CSVs should mirror the results of what it would be through using the download button, and show what is shown on the search results page.  

The API is available for use without the need of Google Login using a parameterized static URL.


***
# Instructions:
* The CSVDownload is CASE SENSITIVE, so you must use "?CSVDownload" and not "?csvdownload", as well as the proper casing for each parameter being used such as "subjectArea=" and not "subjectarea="
![](https://i.imgur.com/pvjiXDq.png)
* The CSV download must always include a quarter parameter, so make sure to add “quarter =____” to the end of the link unless using [multiquarter search](https://github.com/ucsb-cs56-w20/ucsb-courses-search/wiki/Download-as-CSV-API-Instructions/_edit#multiquarter-search).
* Separate parameters using a “&” between the parameters (e.g. subjectCode=CMPSC&quarter=20202)

## List of working parameters:  
###   Quarter:
      * "quarter=_____"
      * Quarters are denoted by their year first and then position in the year
         * 20202 - Spring 2020
         * 20201 - Winter 2020
         * 20194 - Fall 2019
         * 20XX3 - Summer 20XX
         * 20XX2 - Spring 20XX

###   Multiquarter Search:
      * “beginQ=_____&endQ=_____”
      * beginQ and endQ follow the same quarter format as the above, but be sure to
        make beginQ earlier than endQ
      * Ex:
         * beginQ=20201&endQ=20202 - Winter 2020 to Spring 2020 is valid
         * beginQ=20201&endQ=20172 - Winter 2020 to Spring 2017 is INVALID

###   Subject Area/Department:
      * “subjectArea=_____”
      * Ex:
         * CMPSC   - Computer Science
         * ANTH    ​- Anthropology
         * ART     - Art
         * ARTHI   - Art History
      * Courses with a space fill the space with a +
         * BL+ST   - Black Studies (normally BL ST on GOLD)
         * MATH+CS - Mathematics (Creative Studies) (normally MATH CS on GOLD)

###   Course Level:
      * “courseLevel=_____”
         * L - Undergrad-Lower Division
         * S - Undergrad-Upper Division
         * U - Undergrad-All
         * G - Graduate
         * A - All

###   Course Number:
      * “course=_____”
      * Using Course Number for search, try to be as specific as possible in matching what 
        it would be like if it were to be on GOLD
      * Ex:
         * CMPSC 56 - Computer Science 56
         * WRIT 2 - Writing 2

###   Instructor:
      * “instructor=_____”
      * Ex:
         * Conrad
         * Mirza

###   College:
      * “college=_____”
        * ENGR - College of Engineering
        * CRST - College of Creative Studies
        * L%26S- College of Letters and Science

###   GE Area:
      * “area=_____”
      * Ex.
        * A1
        * A2
        * B
        * C
        * F

## Parameters not currently working:

* Start time GE Search
* Multiple Area Search By GE

***

# Examples
### Example input: 
**https://ucsb-courses-search.herokuapp.com/CSVDownload?subjectArea=CMPSC&quarter=20202&courseLevel=L**  
![](https://i.imgur.com/W0K1NVK.png)
Once pressing enter on the URL, a direct download should start (tested to work on Chrome, Firefox, and Microsoft Edge).

The CSV file to be downloaded will be titled with the parameters used.
The three parameters being used in this case are:
   * **Computer Science** → subjectArea=CMPSC
   * **Spring 2020** → quarter=20202
   * **Undergrad- Lower Division** → courseLevel=L  

So the file will be named CMPSC-L-20202.csv
![](https://i.imgur.com/Pndrqfx.png)

### Expected output: CMPSC-L-20202.csv
![](https://i.imgur.com/BTkycX2.png)

### Example input: 
Want to see every class Prof. Conrad has taught from Spring 2017 to Spring 2020?
Parameters:
   * **Conrad ** → subjectArea=CMPSC
   * **Spring 2017 to Spring 2020** → beginQ=20172&endQ=20202

URL: https://ucsb-courses-search.herokuapp.com/CSVDownload?instructor=Conrad&beginQ=20172&endQ=20202
### Expected output: CONRAD-20172-20202.csv
![](https://i.imgur.com/JQ190Me.png)

### Example input: 
Need to find a GE for area F that will fulfill the College of Engineering, but only in Art History and for Winter 2020?
Parameters:
   * **Area F** → area=F
   * **College of Engineering** → college=ENGR
   * **Art History** → subjectArea=ARTHI
   * **Winter 2020** → quarter=20201

URL: https://ucsb-courses-search.herokuapp.com/CSVDownload?area=F&college=ENGR&subjectArea=ARTHI&quarter=20201
### Expected output: ARTHI-ENGR-F-20201.csv
![](https://i.imgur.com/uGf7rQh.png)

***

## Using Search Results for CSV Download
If you've been using ucsb-courses-search for a while, you may have noticed that the URL for the search results page looks similar to the URLs you can create for directly downloadable static links.

However, it must be noted that search results might not have the same parameter names as the ones used for CSVDownload.  
This is the case when using search by department or trying to search by one of the unsupported parameters listed [here](https://github.com/ucsb-cs56-w20/ucsb-courses-search/wiki/Download-as-CSV-API-Instructions/_edit#parameters-not-currently-working).

For the last example, we searched for an Area F GE in the College of Engineering, specifically only Art History in Winter 2020.
If we had regularly searched for it, we would've gotten this URL:  
https://ucsb-courses-search.herokuapp.com/search/byge/results?college=ENGR&area=F&quarter=20201
![](https://i.imgur.com/5Zgpu1t.png)  
However, this does NOT return ONLY Art History classes. We can use the same URL and subtract some parts and add our wanted parameters to get it to work as  
https://ucsb-courses-search.herokuapp.com/CSVDownload?college=ENGR&area=F&quarter=20201&subjectArea=ARTHI.

![](https://i.imgur.com/vNRhXhf.png)
![](https://i.imgur.com/CprtkjM.png)
![](https://i.imgur.com/KeSJkJc.png)

### Example URL Edits:
https://ucsb-courses-search.herokuapp.com/search/bydept/results?dept=CMPSC&quarter=20202&courseLevel=L  
 → https://ucsb-courses-search.herokuapp.com/CSVDownload?subjectArea=CMPSC&quarter=20202&courseLevel=L  
Change: search/bydept/results to CSVDownload **and** dept=CMPSC to subjectArea=CMPSC  

https://ucsb-courses-search.herokuapp.com/search/byinstructor/multiquarter/results?instructor=Conrad&beginQ=20194&endQ=20202  
 → https://ucsb-courses-search.herokuapp.com/CSVDownload?instructor=Conrad&beginQ=20194&endQ=20202  
Change: search/byinstructor/multiquarter/results to CSVDownload  

https://ucsb-courses-search.herokuapp.com/search/bycourse/results?course=CMPSC+56&beginQ=20193&endQ=20202  
 → https://ucsb-courses-search.herokuapp.com/CSVDownload?course=CMPSC+56&beginQ=20193&endQ=20202  
Change: search/bycourse/results to CSVDownload  

https://ucsb-courses-search.herokuapp.com/search/byge/results?college=ENGR&area=H&quarter=20202  
 → https://ucsb-courses-search.herokuapp.com/CSVDownload?college=ENGR&area=H&quarter=20202  
Change: search/byge/results to CSVDownload  
