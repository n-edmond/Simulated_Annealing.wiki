# Solving Optimization Problem Using Simulated Annealing in C++

Optimization problems will try to find the best of all possible solutions. One well-known optimization problem is the traveling salesman problem. 
The traveling salesman problem asks the question: Imagine that we have a salesman who must visit a list of cities x distance apart. Knowing this information, what is the best (shortest) route he can take that will visit every city exactly once and return back to his home town (starting point). One way to solve this and several other possible optimization problems is to use Simulated Annealing. 

### TABLE OF CONTENT
* [What is Simulated Annealing](#what-is-simulated-annealing)
* [How to Use Program](#how-to-use-program)
* [References](#references)

#### What is Simulated Annealing

Simulated annealing is a technique using a probability for approximating the optimum of a large search space for optimization problems. It is often used when the search space is discrete (e.g., the traveling salesman problem). This approach is useful for finding approximate global value rather than finding a precise local value. 

The name came from the concepts from metallurgy, or study of the physical and chemical behavior of metallic elements. In molten metal, atoms are free to move around; in a solidified state they are large crystals. If this metal were quenched (or quickly cooled), then these crystals would become irregular and amorphous. If this metal were instead annealed (or cooled very slowly), these crystals become large and regular. The key is slow cooling—atoms bounce in & out of lower energy states, gradually settling down. They will occasionally transition into higher energy states, however, they usually fall into lower energy states. The probability of stepping into a higher energy state is an exponential probability related to the size of the step-up; the constant of proportionality is the Boltzmann constant. If we always take a step downhill with occasional steps uphill, the risk of being trapped in a local minimum is reduced. 

With this being said, the implementation of Simulated Annealing is essentially the same as hill-climbing, except instead of picking the best move, it will choose a random move. If the selected move is a better solution, it is accepted. Otherwise, the algorithm will still move but with some probability less than 1. This probability will decrease exponentially with how much worse the move or by how much which the solution is worsened (e.g. when energy increases). We can use the following equation:

       Prob(accepting uphill move) ~ 1 - exp(deltaE / kT))

Where deltaE is the amount by which the selection has worsened, T is the temperature, and k is Boltzmann’s constant. Check [here](https://www.youtube.com/watch?v=S9vs05eAGN0&ab_channel=EricSchirtzinger) to see a video better describing the algorithm. 

#### How to Use Program
This program demonstrates simulated annealing in action using the idea of finding the most optimal combination of roommates via their compatibility. This program will create an output file that will show the best and worst fitness values, the parameters used, and display the roommates assigned to each room. 

While this program requires no real input from the user and can just be run immediately, the user can change the variables inside the main.cpp file.

![variables](https://github.com/n-edmond/Simulated_Annealing/blob/main/Documentation/variables.png)

When the user runs the program, The program will display a message stating that the program is in process. When the program has completed running, it will state the name of the file to look for.

![display](https://github.com/n-edmond/Simulated_Annealing/blob/main/Documentation/display.png)

The output file will display best/worst fitness values, parameters, and roommates like below:

![output](https://github.com/n-edmond/Simulated_Annealing/blob/main/Documentation/output.png)



#### References
To help with the creation of this code, I have made use of geeksforgeeks, stackoverflow, and the following resources in particular:

https://stackoverflow.com/questions/6665150/getters-and-setters-for-arrays

https://www.geeksforgeeks.org/simulated-annealing/

https://www.youtube.com/watch?v=FyyVbuLZav8&ab_channel=ChallengingLuck
