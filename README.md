# TSP IMPLEMENTATION

Ideas and approaches were discussed with:

Davide Carletto (s339425),
Federico Carollo (s339645),
Alessandro Benvenuti (s343784)

I used AI models to optimize some functions with NumPy efficiency 
for better performance.

## Solution Strategy

The algorithm used to solve the problem is a classic GA (Genetic Algorithm).

## GA Components

**Individual Representation:** each individual is a tuple of tour (list of integer) and fitness

**Population Initialization:** a hybrid initialization was used, based on percentage (20% greedy and 80% random)

**Fitness Function:** sums the total tour distance (to be minimized)

**Parent Selection:** initially, rank-based selection was used for experimentation, then I preferred to switch to tournament selection mainly because, through some tests, it was understood that it improved the minimum distance of the problems.

**Crossover:** Cycle Crossover (CX) was implemented to preserve positions. Two random loci are chosen and the segment between them is copied from the first parent. Finally, the remaining unused values are copied from second parent.

**Mutation:** inversion and swap mutation were initially implemented but I preferred the implementation of Scramble Mutation for better results. In the latter, simply, a segment of the tour is randomly shuffled.

**Survival Selection:** Elitism with Steady-State  
The current population is extended with new offspring, they are sorted by fitness, and finally the best ones are selected.

Based on what was discussed in the last lessons, an adaptive implementation of the mutation_rate parameter was tried. In summary, it increases the mutation_rate if there are no improvements (causing diversification) and decreases otherwise (intensifies).

## Results

| Problem |Size| Best Fitness |
|---------|----|--------------|
| problem_g_10| 10| 1497.66 |
| problem_g_100| 100| 4501.83 |
| problem_g_1000| 1000| 14114.64 |
| problem_g_20 | 20|1756.76 |
| problem_g_200 | 200|6235.92 |
| problem_g_50 | 50|2968.36 |
| problem_g_500 | 500|9651.34 |
| problem_r1_10 | 10|184.27 |
| problem_r1_100 | 100|777.09 |
| problem_r1_1000 | 1000|2579.04 |
| problem_r1_20 | 20|350.79 |
| problem_r1_200 | 200|1118.36 |
| problem_r1_50 | 50|607.11 |
| problem_r1_500 | 500|1744.63 |
| problem_r2_10 | 10|-411.70 |
| problem_r2_100 | 100|-4659.06 |
| problem_r2_1000 | 1000|-49418.54 |
| problem_r2_20 | 20|-796.86 |
| problem_r2_200 | 200|-9603.29 |
| problem_r2_50 | 50|-2232.38 |
| problem_r2_500 | 500|-24578.46 |

