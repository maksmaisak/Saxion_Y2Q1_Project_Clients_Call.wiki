The game's global event broadcasting system provides a mechanism by which instances of a custom class may be delivered to all objects who subscribe to that class. Defining, subscribing to and posting events is extremely easy: 

```csharp
public class OnExampleEvent : BroadcastEvent<OnExampleEvent> {}
```
```csharp
public class ExampleBehavior : MyBehaviour, IEventReceiver<OnExampleEvent>
{
    public void On(OnExampleEvent message)
    {
	// Handle message
    }
}
```
```csharp
new OnExampleEvent().PostEvent();
```

Here's an example of how it's used in `Profiler`, which handles player type profiling:

```csharp
public class Profiler : PersistentSingleton<Profiler>,   
    IEventReceiver<OnEnemyKilled>,  
    IEventReceiver<OnScoreChange>,  
    IEventReceiver<OnCageOpen>,  
    IEventReceiver<OnPortalEntered>  
{  
    [SerializeField] int onEnemyKilledBonus = 4;  
    [SerializeField] int onScoreChangeBonus = 1;  
    [SerializeField] int onPathChangeBonus  = 4;  
    [SerializeField] int onCageOpenBonus    = 3;  
  
    private GlobalState globalState;  
  
    void Start()  
    {  
        globalState = GlobalState.instance;  
    }  
      
    public void On(OnEnemyKilled message)  
    {  
        globalState.profiles[PlayerProfile.Killer] += onEnemyKilledBonus;  
    }  
  
    public void On(OnScoreChange message)  
    {  
        globalState.profiles[PlayerProfile.Achiever] += onScoreChangeBonus * message.scoreDelta;  
    }  
  
    public void On(OnCageOpen message)  
    {  
        globalState.profiles[PlayerProfile.Socializer] += onCageOpenBonus;  
    }  
  
    public void On(OnPortalEntered portal)  
    {  
        if (portal.kind == Portal.Kind.BonusLevelEntry)  
            globalState.profiles[PlayerProfile.Explorer] += onPathChangeBonus;  
    }  
}
```

# Implementation

### [Source code](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/tree/master/Assets/_Own/Scripts/Utility/EventsBroadcasting)

<img src="https://78.media.tumblr.com/8eb5cb46fd039b3edd709a03b42a88a9/tumblr_pfda5uIN6M1xfcnavo1_r2_1280.png" width="100%" alt="image">

The event queue is maintained by an [`EventsManager`](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/blob/master/Assets/_Own/Scripts/Utility/EventsBroadcasting/EventsManager.cs), a singleton under `DontDestroyOnLoad`. Whenever an event is fired, it either puts it on the queue to be delivered the next `FixedUpdate`, or delivers it immediately, based on its specified delivery type. If no delivery type was specified, it falls back to the default one, configurable in the inspector.

In order to receive events, an object must be registered with the events manager via `EventsManager.instance.Add(obj)`. To avoid doing that manually, scripts may inherit from [`MyBehaviour`](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/blob/master/Assets/_Own/Scripts/Utility/EventsBroadcasting/MyBehaviour.cs) (derived from `MonoBehaviour`), which adds itself on `Awake`, and removes itself in `OnDestroy`.

Each [`BroadcastEvent`](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/blob/master/Assets/_Own/Scripts/Utility/EventsBroadcasting/BroadcastEvent.cs) inheritor has a public static list of handlers (implemented as a standard C# `event`). This way delivering a `BroadcastEvent` is simply a matter of invoking the handlers with the event object as a parameter.

Reflection is used once at startup. For each type that inherits from `BroadcastEvent<TEvent>`, an [`EventReceiverRegisterer<TEvent>`](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/blob/c8515c67cf3191091ec5820c3006548c8892c925/Assets/_Own/Scripts/Utility/EventsBroadcasting/EventsManager.cs#L119-L141) is created. Each is responsible for subscribing/unsubscribing objects that implement [`IEventReceiver<TEvent>`](https://github.com/maksmaisak/Saxion_Y2Q1_Project_Clients_Call/blob/master/Assets/_Own/Scripts/Utility/EventsBroadcasting/IEventReceiver.cs). When registering potential subscribers, each registerer simply checks if the object implements the correct interface and if so, updates the handlers list for the respective event type. Registering and unregistering a given object is then simply a matter of calling `registerer.Add(obj)` or `registerer.Remove(obj)` for each registerer.

Since Reflection is only used once, and interface implementation checking (via a soft cast using the `as` keyword) is only done when registering/unregistering subscribers, this system is very high performance.