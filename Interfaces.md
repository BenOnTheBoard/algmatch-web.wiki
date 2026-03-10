# Agents

All the agent interfaces have been collected into the same file, and made to inherit from one and other. Agents for case without indifference can all be cast to UntiedAgent and those with can be cast to TiedAgent. For some more general functions, we use Agent<any>, the base interface. Agents should be always be created through the AgentFactory class.

# Step

We prefer to pass around agents rather than their names, since it makes the purpose of functions clearer and doesn't requires us to search for the agent matching the name at any point, since we already have the agent. There are still a few cases where I have not had time to change this. In this case though we now have: `freeAgents: Array<Agent<any>>`.

We also introduce StepBuilder, which we most use to initialise blank steps or for the sake of testing. This example is from the preference renderer's tests where we only need to fill in these four fields:
```typescript
mockCommand = new StepBuilder()
  .lineNumber(1)
  .group1Prefs(
    new Map([
      ['1', ['A']],
      ['2', ['B']],
    ]),
  )
  .group2Prefs(
    new Map([
      ['A', ['1']],
      ['B', ['2']],
    ]),
  )
  .relevantPrefs(['1', 'A'])
  .build();
```

# Algorithm

We use this builder for testing too, but its primary use is to create config files for each algorithm service. E.g. `src\app\algorithm-retrieval\algorithm-configs\sm-man-egs.config.ts`. These files export an AlgorithmBuilder object containing all the information we want to display to the user about the algorithm.

This allows us to avoid placing all of this information in the file for the algorithm retrieval service. It is reduced to the single responsibility of adding the specific matching algorithm service to the config and then calling `build()`.