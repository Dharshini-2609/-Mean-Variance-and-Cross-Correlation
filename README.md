# -Mean-Variance-and-Cross-Correlation

## EXPT.NO.5	SIMULATION OF MEAN AND VARIANCE USING SCILAB

### AIM
To write a program for mean, variance and cross correlation in SCILAB and verify the output.

### EQUIPMENTS NEEDED

●	Computer with i3 Processor

●	SCI LAB


### ALGORITHM
1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation PROCEDURE
●	Refer Algorithms and write code for the experiment.
●	Open SCILAB in System
●	Type your code in New Editor
●	Save the file
●	Execute the code
●	If any Error, correct it in code and execute again
●	Verify the generated results


# PROGRAM
```
clear;
clc;

// MEAN VALUE

function X=f(x)
z=6*(1-x)^2;  // Marginal Probability Density Function
X=x*z;
endfunction

a=0;
b=1;

EX=intg(a,b,f);  // Mean value of X

function Y=c(y)
    z=6*(1-y)^2;  // Marginal Probability Density Function
    Y=y*z;
endfunction

EY=intg(a,b,c);  // Mean value of Y

disp("Mean of X =",EX);
disp("Mean of Y =",EY);

// VARIANCE

function X=g(x)
    z=6*(1-x)^2;  // Marginal Probability Density Function
    X=x^2*z;
endfunction

EX2=intg(a,b,g);

function Y=h(y)
    z=6*(1-y)^2;  // Marginal Probability Density Function
    Y=y^2*z;
endfunction

EY2=intg(a,b,h);

vX2=EX2-(EX)^2;  // Variance of X
vY2=EY2-(EY)^2;  // Variance of Y

disp("Variance of X =",vX2);
disp("Variance of Y =",vY2);

// CROSS CORRELATION

x=input("Type in the reference sequence = ");
y=input("Type in the second sequence = ");

n1=max(size(y))-1;
n2=max(size(x))-1;

r=corr(x,y,n1);

plot2d3(r);
xtitle("Cross Correlation","Lag","Correlation");
```

### CALCULATION
<img width="1080" height="1126" alt="image" src="https://github.com/user-attachments/assets/1e6997f3-c0df-4426-ba93-c2fdff57b713" />
<img width="830" height="1280" alt="image" src="https://github.com/user-attachments/assets/2f9bebbb-2ac9-42f4-b119-5fae160f745d" />
<img width="1280" height="1271" alt="image" src="https://github.com/user-attachments/assets/26c1a2a8-3eb2-418c-ab0c-bb8a6a1873d9" />

### TABULATION
<img width="802" height="1280" alt="image" src="https://github.com/user-attachments/assets/7bd0fc18-766e-4960-a648-7f73b0ce5fda" />
<img width="1280" height="809" alt="image" src="https://github.com/user-attachments/assets/fc5a69d5-c2db-4170-b93f-1d094c0fb503" />

### OUTPUT
<img width="331" height="191" alt="image" src="https://github.com/user-attachments/assets/67ad9329-a640-41ea-8930-6858936e7e2c" />
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/23fafbe4-da4d-4b2a-b7a1-168038387a50" />

### RESULT
Thus the mean , variance and cross correlation are executed in Scilab and output is verified. 
