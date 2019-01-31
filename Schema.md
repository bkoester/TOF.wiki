# Schema
Student data is arranged into two tables. The columns in these tables are as-is in LARC at Michigan. This should be sufficient to take advantage of most of the tools we have here.

## Student-Course Table
Courses taken by a student and grade received are recorded here. This may be multiple lines per student.

`STDNT_ID:` Anonymous ID of the student, used to merge with columns of the student record table.   
`SBJCT_CD:` Subject area of course.   
`CATLG_NBR:` Catalog number of the course.   
`TERM_CD:` Term the course was taken. <br/>
`TERM_SHORT_DES:` The name of the term, which can be parsed to separate out fall, winter, etc. terms. 

## Student-Course Table

`FIRST_TERM_ATTND_CD:` First term of attendance. <br/>
`FIRST_TERM_ATTND_SHORT_DES:` Name of the first term of attendance. <br/>
`LAST_TERM_ATTND_CD:` Last term (usually in which a degree was granted). <br/>
`LAST_TERM_ATTND_SHORT_DES:` Description of the last term.<br/>
`UM_DGR_X_MAJOR_Y_DES:` Degree(s) and major(s) received (X = 1,2, Y=1,2). This allows us to pick up 2x,3x majors.