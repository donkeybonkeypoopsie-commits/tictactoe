# Tic-tac-toe Game Description

**Description**
---
This code was created using C/C++ programming language. It includes the function declaration at the very beginning, allowing for the code to be more easily read and organized.


**Code Overview**
---
This code consists of bools, loops and if/and statements each serving a specific purpose. The boolean was implemented to check if valid moves were being made by both the computer and human, determine which player has won and ask if they want to play again. The loops served two main purposes, one was to keep the game running until someone wins. And the other was to make sure valid squared were being chosen. As for the if/and statements, the main use for them was to check all the possible solutions to win the game.  

While writing and testing the code, I also noticed that it would be stuck in an infinite loop if a letter was inputed so that is what the following line of code was implemented for:

                ```
                if (scanf("%d", &move) != 1) {
                    printf("Invalid input. Please use a number.\n");
                    while (getchar() != '\n') {
                    }
                    continue;
                   }
                   ```

 This checks if the inputted variable is valid (a number 0-8) and will display a message for the player to input a number if not.

The code is also broken down into individual functions to help with the organization of each element. It also helped with creating the code and testing it to understand which parts needed improvement. As for selecting the type of function, the voids were used when no value needed to be returned, int was used to return integer, char to return letters and bool to determine whether a condition was true or false.


**How to Run**
---
To run this code, compile it on your PC, then:

The screen will display a tic-tac-toe board with numbers ranging from 0-8 in each empty square. You will be player O and go first each time while the computer is X. To play, follow the printed out instructions and type in the number corresponding to the square you want to select. You and the computer will take turns selecting squares until someone wins or the game results in a draw. To play again you can type Y or Q to quit. 

Enjoy playing!
