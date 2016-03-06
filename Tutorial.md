### CRON expression validation:
1. Instantiate lexer with your expression <br/>
`Lexer lexer = new Lexer("* * * * * *");`
2. Instantiate parser, use lexer you instantied.<br/>
`CronParser parser = new CronParser(lexer);`
3. Call parsing function (AST produced as a result).<br/>
`RootComponentNode ast = parser.ComposeRootComponents();`
4. Instantiate CronRulesNodeVisitor <br/>
`CronRulesNodeVisitor crn = new CronRulesNodeVisitor();`
5. Run visitor by passing it to produced nodes.<br/>
`ast.Accept(crn);`<br/><br/>

CronRulesNodeVisitor exposes properties to check validity of your CRON expression: <br/>
1. `CronRulesNodeVisitor.IsValid` <br/>
2. `CronRulesNodeVisitor.ValidationErrors`

### CRON expression evaluation:

It contains the same steps as previous section except for in step where you instantiate CronRulesNodeVisitor, you have to instantiate CronTimelineVisitor which will allow you to get evaluator. <br/>

CronTimelineVisitor exposes additional property you would like to use to get evaluator: <br/>
1. `CronTimelineVisitor.Evaluator`

_Important thing to notice is that your nodes must be visited **before** you will try take evaluator object_. The reason for that is becouse visitor object will expand AST into some complex objects required by evaluator object.

### How could You create own evaluators (for example sentence evaluator):

It should be very easy and there are two general choices. First option is to implement `INodeVisitor` and `IEvaluable<T>` interfaces. You will create class which doesn't check any cron rule. Second option is to inherit from `CronRulesNodeVisitor` and add addiotional interface `IEvaluable<T>`. This interface allows you to define property with your evaluator object. Feel free to override one or more inherited methods to implement your own logic. Don't forget that you will want to check if your currently visiting node is valid. You can do this by call `base.Visit(node)`.

### Exception handling (still require more works)

When someone typed wrong expression, and you find out which node contains such mistake, you have neat object of type `TextSpan` called `FullSpan` which associate bad node with source text. Every node contains this property. It contains properties `int Start { get; }`, `int Length { get }` and `int End { get }` with information about where bad node start and stop. Fell free to show your user, where he made a mistake or perform more advanced analysis.











