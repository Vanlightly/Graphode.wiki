## Currently supported navigation

- Concrete method to concrete method
- Concrete method to interface method
- Concrete method to abstract method
- Concrete method to any method with generics
- Delegates*
- Async/await methods
- Methods with yield

*Graphode walks the assignment graph backwards to find where a method was assigned to this delegate instance. If code is overly-complex, the method may not be detected. See the Delegates section below for more details.

## Currently not supported navigation:
- Funcs passed as method arguments.
- Reflection based invocations

## Delegate Navigation
The example application WhaleSightingsInc.WebService uses delegates (in a fairly silly way) to assign database access methods to different whale recognition algorithms.

When a new whale sighting is added, we apply a whale recognition algorithm.

```csharp
public void AddSighting(WhaleSighting sighting)
{
    foreach(var recognizer in WhaleRecognitionFactory.BuildRecognizers(_recognitionModelsRepository))
    {
        var result = recognizer.Recognize(sighting);
        if (result.IsMatch)
            sighting.Species = result.Species;
    }
            
    _whaleSightingRepository.Add(sighting);
}
```
A factory creates a few different recognizers. Each recognizer is given a delegate to execute that loads their machine learning recognition model.
```csharp
public delegate SpeciesModel LoadModel();

public static List<IWhaleRecognizer> BuildRecognizers(IRecognitionModelsRepository recognitionModelsRepository)
{
    var humpBackRecognizer = new GenericRecogizer(recognitionModelsRepository.LoadHumpBackWhaleModel);
    var finRecognizer = new GenericRecogizer(recognitionModelsRepository.LoadFinWhaleModel);
    var blueRecognizer = new BlueWhaleRecognizer(recognitionModelsRepository.LoadBlueWhaleModel);

    var recognizers = new List<IWhaleRecognizer>();
    recognizers.Add(humpBackRecognizer);
    recognizers.Add(finRecognizer);
    recognizers.Add(blueRecognizer);

    return recognizers;
}
```
Humpback and Fin whales have generic recognizers and the Blue whale has a detected recognizer.
```csharp
public class GenericRecogizer : IWhaleRecognizer
{
    private LoadModel _modelLoader;

    public GenericRecogizer(LoadModel modelLoader)
    {
        _modelLoader = modelLoader;
    }

    public RecognitionResult Recognize(WhaleSighting sighting)
    {
        var model = _modelLoader();

        // some amazing whale recognition code based on our whale model that can be applied to multiple species
        //...

        return new RecognitionResult();
    }
}

public class BlueWhaleRecognizer : IWhaleRecognizer
{
    private LoadModel _modelLoader;

    public BlueWhaleRecognizer(LoadModel modelLoader)
    {
        _modelLoader = modelLoader;
    }

    public RecognitionResult Recognize(WhaleSighting sighting)
    {
        var model = _modelLoader();

        // some amazing whale recognition code based on our whale model and specific to blue whales
        //...

        return new RecognitionResult();
    }
}
```
We can see the Full Graph created by Graphode correctly detects the usage of the delegate and is able to navigate its invocation to the correct methods.
![](https://github.com/Vanlightly/Graphode/blob/master/images/Delegates.PNG)

## Func/Action Navigation
Funcs and Actions can be passed just like delegates and so we face the same challenge of knowing what particular methods they execute. Currently Graphode does not support true Func/Action navigation. When the creation of a func or action is detected, it is currently assumed that it is executed from the same place. Better support is coming in the future.