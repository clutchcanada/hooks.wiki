# Graveyard

## The following are hooks that we have created in the past, but no longer use for a number of reasons

**useStepState:**
- It's almost always better to declare the step which you are navigating to directly, rather than calling `nextStep()` or `previousStep()`.
    - Better: `goToStep(SECOND_STEP)`
    - Worse:  `nextStep()`
- Most of the time, there are a number of different flows in which a user can access a UI component that involves steps. In which case, `resetSteps()` May not always want to default to the first step. Additionally, it is helpful for developers to see which step the UI is being reset to rather than calling a method 