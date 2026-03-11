# Problem

Amongst the implementations of the algorithm, there were a few obvious issues:
1) The differentiation between approaches (i.e. GS, EGS) was made for SM at a higher level than the problem was defined,
2) The files which name the SR and SPAS problem classes didn't actually fully define these problem classes,
3) Total intermixing of presentation (step-saving) logic with algorithm logic,
4) Repeated code across the two HR algorithms,
5) `EGSOneToMany` was only extended by `SM-EGS` which is a one-to-one case,
6) `capacityMap` wasn't a map even though this is obviously the role it is playing (it was an object),
7) Confused variable names like `originalGroup1CurrentPreferences`,

# Solution

![Hierarchy of Implementations](https://raw.githubusercontent.com/BenOnTheBoard/individual-project/master/wikiAssets/algorithmHierarchy.png)

Each file named after a problem class handles the generation of agents and their preference. It also defines the stability condition. That is to say, its sole responsibility is defining the problem. The implementations which extend from these classes have only to provide the algorithm itself, and a manner of saving that execution for display to the user. Additionally, note that the creation of agent interfaces uses the new factory pattern.