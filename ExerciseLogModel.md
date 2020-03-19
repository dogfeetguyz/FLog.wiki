# ExerciseLogModel

Structure that is used for holding Exercise log data.

``` swift
public class ExerciseLogModel: ViperEntity
```

## Inheritance

[`ViperView.ViperInteractorInput.ViperInteractorInput.ViperInteractorOutput.ViperPresenter.ViperEntity`](ViperView_ViperInteractorInput_ViperInteractorInput_ViperInteractorOutput_ViperPresenter_ViperEntity)

## Properties

## exerciseTitle

Exercise title for this log

``` swift
var exerciseTitle: String = ""
```

## set

Each set for this log containing weight and repetitions

``` swift
var set: [SetModel]
```
