The Major Cleaning rules in Order:

1. If "RP_TOTPOP==0&(AGE0513>0|AGE1417>0|AGE1824>0)" -> SET AGE0513, AGE1417, AGE1824 to 0.

1. If "RP_TOTPOP<AGE0513+AGE1417+AGE1824" -> Use the DIST average percent instead for all three age factors.

1. If "RP_TOTPOP>=10 & AGE0513==0" or "RP_TOTPOP>=10 & AGE1417==0" or "RP_TOTPOP>=10 & AGE1824==0", replace AGE factor with the DIST average.

1. If 'RP_TEMP >=5 & RETEMP + SEREMP + OTHEMP + AGEMP + MANEMP + WHOEMP == 0', Replace TEMP factors with the SDIST Average.
1. If "abag_TOTHH_dist > 0 & abag_HHPOP_dist == 0 & TAZ <= 1490", Make HHPOP = TOTPOP = abag_TOTHH_dist * (City Average HHPOP/TOTHH )

1. If "abag_TOTHH_dist > 0 & abag_HHPOP_dist == 0 & TAZ > 1490", Make HHPOP = TOTPOP = abag_TOTHH_dist * (Superdistrict HHPOP/TOTHH ) 

1. If "abag_HHPOP_dist > abag_TOTPOP_dist", set HHPOP to TOTPOP

1. If "abag_EMPRES_dist > abag_HHPOP_dist | abag_TOTHH_dist >= 50 & abag_EMPRES_dist == 0", 
set EMPRES to HHPOP * (SD or City avg_EMPRES/HHPOP)
