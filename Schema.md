# Schema
Student data is arranged into two tables. The columns in these tables are as-is in LARC at Michigan. This should be sufficient to take advantage of most of the tools we have here, and there are quick descriptions of each here.

## Student-Course Table
Courses taken by a student and grade received are recorded here. This is usually multiple lines per student, and forms the basis for the courses that will be considered in the similarity calculation.<br/>
`STDNT_ID:` Anonymous ID of the student, used to merge with columns of the student record table.   
`SBJCT_CD:` Subject area of course.   
`CATLG_NBR:` Catalog number of the course.<br/>   
`CRSE_ID_CD:` A unique course code that is fixed over all terms, AND over changes to the catalog number.<br/> 
`CLASS_NBR:` A unique identifier for each term of a course.<br/> 
`TERM_CD:` Term the course was taken. <br/>
`TERM_SHORT_DES:` The name of the term, which can be parsed to separate out fall, winter, etc. terms. 


## Student-Record Table
This contains columns that allow us to filter out the types of students we wish to consider, allow their degree outcomes.<br/>
`ENTRY_TYP_SHORT_DES`: Freshman entry, transfer, something else? Usually we set this to freshman.<br/>
`PRMRY_CRER_CD`: College of admission. <br/>
`FIRST_TERM_ATTND_CD:` First term of attendance. <br/>
`FIRST_TERM_ATTND_SHORT_DES:` Name of the first term of attendance. <br/>
`LAST_TERM_ATTND_CD:` Last term (usually in which a degree was granted). <br/>
`LAST_TERM_ATTND_SHORT_DES:` Description of the last term.<br/>
`UM_DGR_X_MAJOR_Y_DES:` Degree(s) and major(s) received (X = 1,2, Y=1,2). This allows us to pick up 2x,3x majors.