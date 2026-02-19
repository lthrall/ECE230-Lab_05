# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name 
Lance Thrall, Calvin Mckee

## Lab Summary
In this lab we created circuits from two truth tables and then connected the output from one as an input to another
with a wire in top.v. We also selected the switches and leds we needed by editing the constraints file. The end result
was a circuit where the first 4 switches control circuit A, with the output serving as the input A in circuit B and the
last three switches controlling the last three inputs of circuit B.
## Lab Questions

### 1 - Explain the role of the Top Level file.
The top level file implements the circuit modules we designed into the overall circuit. It does this 
by declaring the physical inputs/outputs for instances of our circuit modules as well as how the 
instances connect.

### 2 - Explain the function of the Constraints file.
The constraints file specifies the physical components that we will be using from the basys board. All components that we used
had to be specified in the constraints in order for the circuit to write to the board.

### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
The minterms and maxterms we selected resulted in the correct outputs. 
Our function for circuit A was:
    y = (~A) & (A | D)
which we realized is not as efficent as the minterm version, so what we implemented was 
    y = ~A & D
and our function for circuit B was:
    y = (~C & D) | (A & B) | (B & ~D)
which was just as efficient as the maxterms version.
