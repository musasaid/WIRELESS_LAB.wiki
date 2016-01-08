 NAME             REG NO           Course
MICHAEL SAMWEL   T/UDOM/2013/04792 BSc TE
CAROLI GODWIN L  T/UDOM/2013/04825 BSc TE
YAKOBO YAKUBONA  T/UDOM/2013/04801 BSc TE
MUSSA HAMAD S    T/UDOM/2013/04773 BSc TE
DAUDI KELVIN     T/UDOM/2013/04814 BSc TE
EMMANUEL SPENAS  T/UDOM/2013/04832 BSc TE

Answers to lab 1 Question;
1. In tictoc.ned file.
2. The network has two 2 nodes and one 1 link.
3. Initialize () function creates a message object cMessage and send it out on gate out.
4. handleMessage function it allows the other modules just to send it back to the previous module,
which result in messages to continuously ping-pong.
5. Initialize () function is called by send () simulation kernel only once at beginning of simulation.
6. Define_modules () macro registers Txc1 in OMNeT++, YES because if you remove omnetpp,h
library, Txc1 will be undefined.
7. YES.
8. A. Result is “No more event – simulation ended at event t#1,t=0”.
B. YES No error, NO error occur “tictoc1.exe has stopped working”.
C. Error occur “Error in module (Txc1) Tictoc.tic (id=2) during network initialization