# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
%Name: Sunil nath M.J   Reg No:212224053004
clear all;
close all;
clc;

% INPUT SEQUENCE
a = input('enter the starting of x(n): ');
x = input('enter the x(n) sequence: ');

n_a = a : length(x)+a-1;

figure(1);
stem(n_a,x);
xlabel('time');

ylabel('amplitude');
title('input sequence');

% IMPULSE SEQUENCE
b = input('enter the starting of h(n): ');
y = input('enter the h(n) sequence: ');

m = b : length(y)+b-1;

figure(2);
stem(m,y);
xlabel('time');
ylabel('amplitude');
title('impulse response');
% {2,-1,4,9,-3}*{3,-4,1,1,-2.3,5}
% LINEAR CONVOLUTION
z = conv(x,y);

n1 = a+b : length(z)+a+b-1;

figure(3); 
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');


## OUTPUT:
<img width="896" height="731" alt="image" src="https://github.com/user-attachments/assets/c6cefc4b-7ef6-4826-9086-18bcbe5b0501" />
<img width="942" height="716" alt="image" src="https://github.com/user-attachments/assets/5dc2b1d2-8935-4d24-af23-7aa8f52ad192" />
<img width="700" height="525" alt="lim" src="https://github.com/user-attachments/assets/b90f606c-bc59-4d45-90d7-5a3f2a8cd27f" />




## RESULT:
<img width="1600" height="1035" alt="image" src="https://github.com/user-attachments/assets/b5580299-7559-4fbb-9c5e-ce70b91baefa" />

