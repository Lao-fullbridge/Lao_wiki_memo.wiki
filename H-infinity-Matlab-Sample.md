# Robust Control of an Active Suspension
This example loosely follows the Mathworks shipping example by the same name.


## Quarter-Car Suspension Model
```clear
% Physical parameters
mb = 300; %kg
mw = 60; %kg
bs = 1000; %N/m/s
ks = 16000; %N/m
kt = 190000; %N/m

% State matrices
A=[0 1 0 0; [-ks -bs ks bs]/mb; ...
   0 0 0 1; [ks bs -ks-kt -bs]/mw];
B=[0 0; 0 1e3/mb; 0 0; [kt -1e3]/mw];
c=[1 0 0 0; 1 0 -1 0; A(2,:)];

qcar = ss(A,B,C,D);
qcar.StateName = {'body travel (m)'; 'body vel (m/s)'; ... 
'wheel travel (m)'; 'wheel vel (m/s)};
qcar.InputName = {'r'; 'fs'};
qcar.OutputName = {'xb'; 'sd'; 'ab'};
%Nominal Actuator Model
ActNom = tf(1,[1/60 1]);
ActNom.InputName ='u';
ActNom.OutputName = 'fs';
```

## Design Setup

