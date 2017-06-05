There's a case when you need to split your events with a key that is not contained in your event. A lookup service is provided by prettygoat to do so.
Imagine you have a projection that maps the users of the system with the assets they own. With the lookup service it will be easy to split asset-related events for the users' id (an information that is not present in the event).


You can start by writing a projection that implements the LookupModel interface.

```typescript
import {Private, IProjection, IProjectionDefinition, Projection, LookupModel} from "prettygoat";

@Projection("UsersByAsset")
@Private() //Don't expose the projection on the web since it contains sensitive data
class UsersByAssetProjection implements IProjectionDefinition<LookupModel> {

    define():IProjection<LookupModel> {
        return {
            name: "UsersByAsset",
            definition: {
                $init: () => { 
                  return {
                    timestamp: null,
                    lookup: {}
                  };
                },
                "AssetRegistered": (state, payload, event) => {
                  state.timestamp = event.timestamp;
                  state.lookup[payload.assetId] = [];
                  return state;
                },
                "AssetAssociated": (state, payload, event) => {
                  state.timestamp = event.timestamp;
                  state.lookup[payload.assetId].push(payload.userId);
                  return state;
                }
            }
        };
    }
}
```

After the lookup has been defined you should inject the lookup in your projection.
Register the lookup in a module.

```typescript
import {ILookup, ILookupFactory} from "prettygoat";

container.bind<ILookup>("ILookup").toDynamicValue(() => {
  let factory = container.get<ILookupFactory>("ILookupFactory");
  return factory.lookupFor<UsersByAssetProjection>("UsersByAsset");
}).whenInjectedInto(PositionsForUsersProjection);
```

And use it in a projection.

```typescript
import {IProjection, IProjectionDefinition, Projection, ILookup} from "prettygoat";

@Projection("Positions")
class PositionsForUsersProjection implements IProjectionDefinition<any> {
    
    constructor(@inject("ILookup") private lookup: ILookup) {
    }

    define():IProjection<any> {
        return {
            name: "PositionsForUsers",
            definition: {
                $init: () => { return {}; },
                "PositionReceived": (state, event) => {
                  state.position = event.position;
                  return state;
                }
            },
            split: {
              // Sync the projection to the lookup projection in order to guarantee split consistency
              "AssetAssociated": (payload, event) => this.lookup.sync(event.timestamp).then(() => payload.userId),
              "PositionReceived": (payload) => this.lookup.keysFor(payload.assetId)
            }
        };
    }
}
```

That's it!