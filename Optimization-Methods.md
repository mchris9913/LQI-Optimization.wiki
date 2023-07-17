# Genetic Algorithm

The genetic algorithm is broken down into three stages. Parental selection, crossover, and mutation.

## Parental Selection

For parental selection we utilize a tournament selection style.

```Julia
function tournament(population::Vector{sample}, k::Int64)
    parents = Vector{Vector{sample}}()
    n = length(population)
    for j = 1:n
        temp = rand(population, k)
        order(temp)
        push!(parents, temp[1:2])
    end
    return parents
end
```

Here the inputs are the population to participate in the tournament and the number of participants. The number of participants is set to be less than the total population size to provide some stochasticity in the parent selection. This allows for a longer search of the design space. To ensure the population is kept at a constant size we run the tournament n times to choose 2n total parents. For each tournament, k members of the population are randomly selected for participation and the participants are placed in ascending order based on score. The first two in the list are selected as a parental set. The vector of all parental sets is then returned.

## Crossover

For crossover, we utilize each parents q vector as the real numbered chromosomes. Each parent's q vector is scaled and summed to allow each parent to have some influence over the child's characteristics.

```Julia
function crossover(parents::Vector{Vector{sample}}, lambda::Float64)
    return [lambda*i[1] + (1-lambda)*i[2] for i in parents]
end
```
The inputs are the parental pairs and the contribution of the first parents. To ensure there is no information added or lost in the crossover, the total scaling of each parents chromosomes is set to 1. The output is a vector of all the new children.

## Mutation

To provide additional stochasticity to the children, random mutations were added to the children's chromosomes. The mutations were sampled from a zero mean normal distribution with a continuously decreasing variance. As the population focuses on the final answer, the mutation variance approaches zero to remove the increased searching from the stochaticity.

```Julia

```

# ADAM

# Hooke Jeeves