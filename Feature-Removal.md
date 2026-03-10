# Edit Preferences

The only feature removed was the ability for the user to edit the preferences lists of the current instance. The motivation for this was that it was an extreme large bug-prone component with several responsibilities and far too much repetition.

If variety is sought, the user is provided with a button for randomly generating a new instance. Where relevant, a toggle is provided to show the execution of the algorithm on cases where a stable solution does or does not exist.

If a user specifically has a question about what would happen in a similar but different instance, they are likely to be able to figure this out from the pseudocode and other provided information in conjunction with the visualisation they are already looking at. 

Therefore, this feature provided little actually benefit to users, whilst being difficult to maintain and requiring much more refactoring work than would have been worth it. Hence, I took the decision to remove it.