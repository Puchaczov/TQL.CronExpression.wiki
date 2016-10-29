# .NET CronExpression Overview
Contents

* [Supported expression types](#)
* [Working with validator](#)
* [Working with timeline evaluator](#)
* [Errors](#)

## Supported expression types

There is two supported modes you can use. 
**StandardDefinition** should be used when expression won't contain seconds and year segment. However, when you work with standard definition, you can optionally define year segment.

The second mode is **ModernDefinition** which you should use with seconds segment.

## Working with validator
To use validator, only what you have to do is instantiate `CronValidator` from `Cron.Converter` namespace and request validation. In response you will receive response you could use to show your user validation result.

Let's see example method:

    public void ValidityTest(string expression)
    {
        var validator = new CronValidator(false); //true or false instructs validator to throw exception when validity fail.
        var request = new ConvertionRequest(expression, ConvertionRequest.CronMode.ModernDefinition));
        var response = validator.Convert(request);
        Assert.IsTrue(response.Output); //of type bool
        Assert.AreEqual(0, response.Messages.Count()); //Messages contains validity fails reason
    }

#Working  with timeline evaluator

To use timeline evaluator, you won't need to know much more than when you performed validation. Let's see how evaluation works:

    public void EvaluationTest(string expression)
    {
        var validator = new CronTimeline(false); //true or false instructs evaluator to throw exception when validity fail.
        var request = new ConvertionRequest(expression, ConvertionRequest.CronMode.ModernDefinition));
        var response = validator.Convert(request);
        Assert.IsNotNull(response.Output); //of type ICronFireTimeEvaluator
        Assert.AreEqual(0, response.Messages.Count()); //Messages contains validity fails reason
    }

When your expression is correct, you will reveice object of evaluator, otherwise null. There is no need to check validation of expression before you request object of evaluator. Validation will be performed internally.

## Evaluating next occurences

After you successfully performed convertion from your string expression to object evaluator, you have object of type `ICronFireTimeEvaluator`. This interface contains three methods/properties

1. `ICronFireTimeEvaluator.ReferenceTime` of type `DateTimeOffset` which allows you provide time from your evaluation will occur.
2. `ICronFireTimeEvaluator.IsSatisfiedBy(DateTimeOffset time)` of type `bool` which allows you to check if provided time will match generated date in future (your `ReferenceTime` must be set to date before your time variable)
3. `ICronFireTimeEvaluator.NextFire()` of type `DateTimeOffset?` - evaluate next accord with provided expression

When you exceed your expression that there is no more results to evaluate, you will receive null instead of DateTimeOffet value.