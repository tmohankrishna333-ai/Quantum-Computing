Quantum programming using IBM cloud Platform



1Q: Create 1 qubit and apply on gate. Predict what you will measure...



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];

&#x09;measure q\[0] -> c\[0];





2Q: Turn a qubit that starts at 0 into a certain 1.



&#x09;Steps:

&#x09;	1. Declare 1 qubit q and classical bit 1 c.

&#x09;	2. x on q\[0]; flips 0---> 1

&#x09;	3. Measure all qubits: c = measure q.

&#x09;	4. Read Probabilities, Statevector and Q-sphere.



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;x q\[0];

&#x09;measure q\[0] -> c\[0];



3Q: Apply z gate to |0>.Does the measurement change..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;z q\[0];

&#x09;c = measure q;



4Q: Prepare |1> and then apply z. What happens to the probabilities..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;x q\[0];

&#x09;z q\[0];

&#x09;measure q\[0] -> c\[0];



5Q: Build a fair quantum coin : 50% 0 \& 50% 1 ?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];





6Q: Apply Y to |0>. How it is different from x..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;y q\[0];

&#x09;measure q\[0] -> c\[0];



7Q: Apply H twice. Predict the result \& explain why..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];

&#x09;h q\[0];

&#x09;measure q\[0] -> c\[0];



8Q: Show that z gate can change the result when it sits between two H gates ?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];

&#x09;z q\[0];

&#x09;h q\[0];

&#x09;measure q\[0] -> c\[0];



9Q: Put S between two H gates. What probabilities do you expect ?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];

&#x09;s q\[0];

&#x09;h q\[0];

&#x09;measure q\[0] -> c\[0];



10Q: Put T between two H gates. Why are their probabilities NOT 50/50..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;h q\[0];

&#x09;t q\[0];

&#x09;h q\[0];

&#x09;measure q\[0] -> c\[0];



&#x20;

11Q: Make a Qubit that gives 0 with 75% \& 1 with 25%... ?





&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;ry(pi / 3) q\[0];



12Q: Create an equal blend using a  rotate instead of H..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;ry(pi /2) q\[0];



13Q: Flip a qubit using a rotational gate...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;ry(pi ) q\[0];

&#x09;

14Q: Apply RX(pi/2) to |0>. What do you measure and what changes in the state...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;rx(pi / 2) q\[0];





15Q: Apply RZ to |0>. Show that the probabilities are not change..?

&#x20;

&#x09;

&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[1] q;

&#x09;bit\[1] c;

&#x09;// rz turns around the vertical axis

&#x09;rz(pi / 2) q\[0];





16Q: Make two independent fair coins...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";

&#x09;

&#x09;qubit\[2] q;

&#x09;bit\[2] c;



&#x09;h q\[0];

&#x09;h q\[1];





17Q: Set the control to 1 and apply CNOT. What is the target...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;x q\[0];

&#x09;cx q\[0], q\[1];







18Q: Apply CNOT with the control left at 0. What is the Target..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;cx q\[0], q\[1];



19Q: Move the 1 from qubit 0 to Qubit 1 ..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;x q\[0];

&#x09;swap q\[0], q\[1];





20Q: Apply CZ to |11>. I the phase visible in the probabilities ..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;x q\[0];

&#x09;x q\[1];

&#x09;cz q\[0], q\[1];



21Q: Create a bell state b/w (|00> + |11>) / sqrt(2) ...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;h q\[0];

&#x09;cx q\[0], q\[1];





22Q: Create a bell state b/w (|00> - |11>) / sqrt(2) ...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;x q\[0];

&#x09;h q\[0];

&#x09;cx q\[0], q\[1];



23Q: Create a bell pair and Un-entangle it back to |00>...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[2] q;

&#x09;bit\[2] c;

&#x09;h q\[0];

&#x09;cx q\[0], q\[1];

&#x09;cx q\[0], q\[1];

&#x09;h q\[0];



24Q: Entangle 3 qubits so they are all 0 or all 1...?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[3] q;

&#x09;bit\[3] c;

&#x09;h q\[0];

&#x09;cx q\[0], q\[1];

&#x09;cx q\[1], q\[2];



25Q: Uniform superposition of 3 qubits..?



&#x09;OPENQASM 3.0;

&#x09;include "stdgates.inc";



&#x09;qubit\[3] q;

&#x09;bit\[3] c;

&#x09;h q\[0];

&#x09;h q\[1];

&#x09;h q\[2];











&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

&#x09;

