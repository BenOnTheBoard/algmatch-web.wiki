# Preamble

I hope that the extensive refactoring I've done makes this a much simpler process than it was before. You should be able to figure out how to do these steps very easily by using my SMT as an example in each case.

# Steps

1) create a config file in `src\app\algorithm-retrieval\algorithm-configs`
2) make this available through the Algorithm Retrieval Service
    1) add it to `mapOfAvailableAlgorithms`
    2) if a solution is not guaranteed to exist add to `possiblyUnstableAlgs` and if you need to retain a list of agents that have been full, or a similar condition add it to `marksAgents`. The first enables the stability toggle and the second enables the marked agents component.
3) make a form in `src\app\forms\agent-count-form` or use an existing one.
4) if you are implementing a new problem class, extend `TiedMatchingAlgorithm` or `UntiedMatchingAlgorithm` in `src\app\algorithms\abstract-classes\problem-definitions`
    1) implement agent and preference generation
    2) define stability
5) add your new implementation in `src\app\algorithms\algorithm-services` by extending the relevant problem class
    1) implement algorithm from pseudocode
    2) add lines, agent selection, and preference styling
6) add relevant explanatory notes to `src\app\algorithm-page\info-sidebar\info-sidebar.component.html`