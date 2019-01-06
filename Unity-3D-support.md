SimpleSockets and SimplMessage can be used in Unity. There is .net standard/.net desktop compatible implementation as well as a UWP implementation, which means that the library can be used both for desktop applications and devices like the Microsoft Hololens.

## Processing callbacks in  Update()
Normally SimplMessage will process each received message directly on a separate thread. However, In many Unity applications you might want to act upon received data in the Unity Update() function. SimplMessage supports this use case with a special callback:

```csharp
client.AddUpdateCallBack<ClassA>((receivedMessage) =>
{
    // get data from received message cast to ClassA
    var receivedObject = receivedMessage.GetContent<ClassA>();
});
```


All incoming messages for this callback will be queued and be processed on the main thread when the following function is called:

```csharp
client.UpdateCallbacks();
```

Because you may need to maintain a certain framerate, you can supply a maximum time in which messages can be processed:
```csharp
client.UpdateCallbacks(TimeSpan.FromMilliseconds(10));
```

## Singleton support
Because of the way the Unity scripting architecture is set up, singletons are used quite often. While one can argue if it the best way to do things, SimplSockets and SimplMessage support this by providing thread-safe singleton implementations for client and server, e.g.:
```csharp
_client = SimplMessageClient.Instance;
```

## Example

These features are shown in more detail in [this example](../blob/master/Examples/Unity3D.cs)