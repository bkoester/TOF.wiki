# Schema
Student data is arranged into two tables. The columns in these tables are as-is in LARC at Michigan. This should be sufficient to take advantage of most of the tools we have here, and there are quick descriptions of each here.

## Student-Course Table
Courses taken by a student and grade received are recorded here. This is usually multiple lines per student, and forms the basis for the courses that will be considered in the similarity calculation.<br/>
**`STDNT_ID:`** Anonymous ID of the student, used to merge with columns of the student record table.  
**`SBJCT_CD:`** Subject area of course.  
**`CATLG_NBR:`** Catalog number of the course.  
**`CRSE_ID_CD:`** A unique course code that is fixed over all terms, AND over changes to the catalog number.<br/> 
**`TERM_CD:`** Institution specific term the course was taken. <br/>
`TERM_SHORT_DES:` The name of the term, which can be parsed to separate out fall, winter, etc. terms.<br/> 
**`GRD_PNTS_PER_UNIT_NBR:`** Translation of final course grade to numerical scale.<br/>
**`UNITS_ERND_NBR:`** Credits earned for course completion.<br/>

## Student-Record Table
This contains columns that allow us to filter out the types of students we wish to consider, allow their degree outcomes.<br/>
**`STDNT_ID`**: Anonymous ID of the student, used to merge with columns of the student course table.<br/>
`ENTRY_TYP_SHORT_DES`: Freshman entry, transfer, something else? Usually we set this to freshman.<br/>
`PRMRY_CRER_CD`: College of admission. <br/>
`FIRST_TERM_ATTND_CD:` First term of attendance. <br/>
`FIRST_TERM_ATTND_SHORT_DES:` Name of the first term of attendance. <br/>
`LAST_TERM_ATTND_CD:` Last term (usually in which a degree was granted). <br/>
`LAST_TERM_ATTND_SHORT_DES:` Description of the last term.<br/>
**`STDNT_GNDR_SHORT_DES:`** Self-identified gender<br/>
`STDNT_DMSTC_UNDREP_MNRTY_CD:` Under-represented minority code.<br/>
**`MAX_ACT_MATH_SCR:`** Maximum ACT Math Score<br/>
**`MAX_ACT_ENGL_SCR:`** Maximum ACT English Score<br/>
**`HS_GPA:`** High School GPA.
`PRNT_MAX_ED_LVL_DES:` Maximum parent level education.<br/>
`UM_DGR_X_MAJOR_Y_DES:` Degree(s) and major(s) received (X = 1,2, Y=1,2). This allows us to pick up 2x,3x majors.