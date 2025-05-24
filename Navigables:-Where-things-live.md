In order to align with the spec, we need to be able to:

- Support browsing context group switching of Navigables
- Support targeting different tabs by name

This means the Navigable code needs an awareness of BrowsingContextGroups which is in the domain of constellation.

Constellation is therefore the authority that manages Navigables and which BCG they belong to.

The consequences of this should inform the structure:

Given a shared struct `NavigableId(Uuid)` then:
- Creation of a Navigable / Top Level Traversable begins with a request to the Constellation to 'register' a new navigable associated with a browsing context / BCG (which? both?)
- Constellation should return the resultant `NavigableId` which is used to create a `Dom<Navigable>`

If we need to find the top-level-traversable for a BC, a little more information may be required in order to determine this:

When requesting a new Navigable via Constellation, we can additional provide an `Option<NavigableId>` to indicate the `parent` of the new Navigable.

If `NavigableId` is actually managed via a struct:

```rust
pub struct NavigableProxy {
   pub navigableId: NavigableId,
   pub parent: Option<NavigableId>
}
```

And we manage this map of `HashMap<BrowsingContextGroupId, HashMap<BrowsingContextId, NavigableProxy>>` Then we can find the top-level traversable given a browsing context:

```rs
pub struct NavigableManager {
    navigables: HashMap<BrowsingContextGroupId, HashMap<NavigableId, NavigableProxy>>,
}

impl NavigableManager {
    pub fn get(&self, bc_group_id: BrowsingContextGroupId, id: NavigableId) -> Option<&NavigableProxy> {
        self.navigables.get(&bc_group_id).and_then(|g| g.get(&id))
    }

    pub fn get_mut(&mut self, bc_group_id: BrowsingContextGroupId, id: NavigableId) -> Option<&mut NavigableProxy> {
        self.navigables.get_mut(&bc_group_id).and_then(|g| g.get_mut(&id))
    }

    pub fn get_traversable_navigable(&self, bc_group_id: BrowsingContextGroupId) -> Option<&NavigableProxy> {
        self.navigables.get(&bc_group_id)
            .and_then(|navigables| navigables.iter().find(|(_, proxy)| proxy.parent.is_none()))
            .and_then(|(_, proxy)| Some(proxy))
    }
}
```

### How to get a `Dom<Navigable>` from a `NavigableId` in Dom?

The naiave approach feels like a `HashMap<NavigableId, Dom<Navigable>` somewhere...but this is too loose. Potentially:

```rs
struct WindowProxy {
  ...
  navigables: Vec<Dom<Navigable>>
}
```

Since the relationship should be contrained such that the browsing context is 1:1 with a BCG, but that BCG can be 1:n with `Navigables` - there should be no case where the `WindowProxy` needs access to a Navigable in another browsing context.

The particulars of `Navigable` such as `DocumentState` and `SessionHistoryEntry` should not need an awareness anything outside of `DOM` excect for history management, but hopefully managing that state can be a responsibility of WindowProxy via Script thread to Constellation.