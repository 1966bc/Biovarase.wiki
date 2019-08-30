Analytical Goals is a function that allows the export of analytical goals data in excel format.

To launch, locate on menu bar, File/Export/Analytical Goals and click on it.

![Analytical Goals Frame](https://user-images.githubusercontent.com/5463566/63989745-cb5f8d00-cae1-11e9-81d1-458a17b8bf8e.png)

After choosing the number of elements, values to export press the export button.

![Analytical Goals elements set](https://user-images.githubusercontent.com/5463566/63989963-8a1bad00-cae2-11e9-9d0c-2a6c160d3ed6.png)

a file like this will be created.

![Analytical Goals File](https://user-images.githubusercontent.com/5463566/63989684-8a677880-cae1-11e9-966a-16eba38b6b00.png)

* A) T sample type
* B) analyte, test name
* C) batch, lot number
* D) expiration 
* E) target of selected control
* F) avg, average compute on elements number
* G) CVa  Coefficient of variation, analytic
* H) Cvw  within-subject biological variation
* I) Cvb between-subject biological variation
* J) Imp% imprecision =ROUND((H2*0.5),2)
* K) Bias% bias =ROUND(SQRT(POWER(H2,2)+POWER(I2,2))*0.25,2)
* L) Tea% total allowable error =ROUND((1.65*J2)+K2,2)
* M) Cvt Coefficient of variation, total
* N) k imp, k imprecision compute as = ROUND(G2/H2,2)
* O) k bias, k bias compute as = ROUND((((F2-E2)/E2)*100)/SQRT(POWER(H2,2)+POWER(I2,2)),2)
* P) TE % total instrumental error
* Q) Drc% critical difference, compute as =(ROUND(SQRT(POWER(G2,2)+POWER(H2,2))*2.77,2))
* R) records 