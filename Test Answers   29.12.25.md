## ***Test Answers***

1. &nbsp;   The Answer is 50% for cat and 50% for dog because the 2 nearest neighbors(A,B) labels is: cat, dog

&nbsp;2.                8 True Positive   ,   3 False Negative  

&nbsp;      2 False Positive   ,    7  True Negative                 

&nbsp;3.        D



&nbsp;4.  

**f(x)** = 2x+1

**x** = 0,1,2,3

**y** = 1,3,5,9

**y\_pred** = 1,3,5,7

**y\_mean** = (1+3+5+9)/4  = 18/4

&nbsp; **MSE** = mean(y-y\_pred)\*\*2 = 0.25



**sse** =sum(y-y\_pred)\*\*2 = 4

**sst** =sum(y-y\_mean)\*\*2 = 35

**R2** = 1-(sse/sst) = 31/35



&nbsp; **n** = 4 (מספר הקבוצות)

**p** = 1 (מספר הפיצרים)

**Adjastive R2** = 1-(1-R2)(n-1) / (n-p-1) = 29/35    





5.X <= 2  Gini left=   0.0      Gini right = 2/3      Gini  Weighted = 2/8 \* 0.0  + 6/8 \* 16/36  = 0.33        Gini Gain = 0.27  

&nbsp;   X <= 3 Gini left = 0.0       Gini right = 4/5      Gini  Weighted =  3/8 \* 0.0 + 5/8 \* 8/25 =  0.2     Gini Gain = 0.3    

X <= 4 Gini left= 0.375     Gini right = 0.375         Gini  Weighted = 4/8\*0.375 + 4/8\*0.375 =0.375      Gini Gain =0.125      

X<= 7 Gini left = 3/7       Gini right = 0.0      Gini  Weighted = 7/8\*25/49 + 1/8\*0 =   0.44        Gini Gain = 0.06         

&nbsp;    **תשובה**:   x <= 3 



6\.  sigmoid = 1 / (1+e^-( b0+b1x))

&nbsp;עבור ביטחון של 70% ועבור נקודה (1,1)  sigmoid = 0.731      B. Above the threshold



7\.  עבור Q = (2,1) הערך שהמודל יפלוט הוא הממוצע בין הלייבלים של הK נקודות הקרובות והלייבל בין 10,20 זה (15)



8\.     3,1,0   

&nbsp;        2,4,1     

&nbsp;       0,1,5       = 12/17 ) Accuracy = (3+4+5) / (3+1+0+2+4+1+0+1+5



9.  B



10\. 3-1\*2+1\*(-1)+2\*1 = 0   הנקודה על הקו, תשובה: C



11\.  B



12\.  B בגלל שמעבר לזה השינוי ממש דעך זה ה  Sweet spot



13\. בתכלס יצא לי A =  שורש 2   B  = 2   C = שורש 6   D = שורש 6 זה אומר שכולם פה הכי קרובות  



14\.  MSE = 2



15\. סטיית תקן = 6.57



16\.  C



17\.  B



18\. (4x8)+(5x2)  /   8+2 = 4.2  תשובה: A



19\.  C 

&nbsp;

20\.  C



21\. B



22\.  B



23\.  B



24\.  C



25\.  B

