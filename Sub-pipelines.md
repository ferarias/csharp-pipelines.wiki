You can create sub-pipelines by just adding a step that **is** actually a pipeline, since both steps and pipelines implement the [IPipelineStep](../blob/master/src/Pipelines.Common/IPipelineStep.cs) interface.

Let's see an example:

![Subpipeline example](https://raw.githubusercontent.com/ferarias/csharp-pipelines/master/doc/img/SubPipelines.png)


```csharp
var pipeline = new Pipeline<string, int>(x => x
  .AddStep(new Step1())
  .AddStep(new Pipeline<ConnectorRequest, ConnectorResponse>(y => y
    .AddStep(new Step2_1())
    .AddStep(new Step2_2())
    .AddStep(new Step2_3()))
  )
  .AddStep(new Step3()));
```

If you need one of the steps to receive a parameter from the *parent* pipeline, you can use the [IPipelineStepWithArgs](../blob/master/src/Pipelines.Common/IPipelineStepWithArgs.cs) interface. See [this page](Sub-pipeline-receive-a-parameter-from-parent) for help.