This section contains details about what each individual in the population contains as well as an initial pseudo-code for implementation.

### Population
An individual in the population is defined as a **sequence of edits** where:

**1. An edit** = one replace/insert/delete mutation operation (e.g. INSERT Node63 Node55, where Node63 is a source and will be inserted after Node55 that is a target). In the system, an edit is represented as a **Patch** object

**2. A sequence of edits** = a list containing 1 or more edits(Patch objects), e.g.:

 Edit1: INSERT Node63 Node55

 Edit2: REPLACE Node44 Node55

**Therefore, one Individual is represented as a List of Patches = a Sequence of Edits**

### Pseudo-code
The following steps describe the initial implementation steps:
1. Provide a faulty .java code as an input
2. Parse the faulty .java code into AST
3. Perform fault localization and identify potential bugs
4. Create a random initial population (random mutation operations + statements = patches) where potentially buggy statements are excluded
5. Loop through the population, take an individual, apply the patches of the individual on the original buggy AST
6. Parse AST back to .java format
7. Compile the new "fixed" .java program (if it fails, exclude this Individual from the population)
8. If it compiles, execute tests, obtain and evaluate fitness
9. Create a new population (if solution has not been found, i.e. not all tests have passed) by applying crossovers and mutations
10. Repeat steps 5-9 until the solution is found or there is no more budget available (such maximum time limit or number of fitness evaluations)