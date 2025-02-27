# Discussion for implementation of `Navigable` in Servo.

[Initial zulip discussion](https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Navigation.20API).

A brief overview of the Spec's definition of `Navigable` and how it relates to existing Servo components.

---

> A browsing context is a programmatic representation of a series of documents, multiple of which can *live within* a single [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)....

The suggestion that BC's "live within" Navigables is odd - the relationship is a little murky.

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s top-level traversable is its [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#active-document)'s [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable)'s [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-top).

Where the top-level traversable (traversable == traversable Navigable) is ancestor Navigable without a parent.

> To get the node navigable of a [node](https://dom.spec.whatwg.org/#interface-node) node, return the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document) is node's [node document](https://dom.spec.whatwg.org/#concept-node-document), or null if there is no such [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable).

Beginning from `Browsing Context`:

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s active window is its [WindowProxy](https://html.spec.whatwg.org/multipage/nav-history-apis.html#windowproxy) object's [[[Window]]](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-windowproxy-window) internal slot value. 

```mermaid
flowchart LR
    BrowsingContext --> WindowProxy --> Window
```

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s active document is its [active window](https://html.spec.whatwg.org/multipage/document-sequences.html#active-window)'s [associated Document](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-document-window).

```mermaid
flowchart LR
    BrowsingContext --> WindowProxy --> Window --> AssociatedDocument
```

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s top-level traversable is its [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#active-document)'s [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable)'s [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-top).

```mermaid
flowchart LR
    BrowsingContext --> ... --> AssociatedDocument --> NodeNavigable
```

However this becomes linked to the `Navigation API` since the relationship of `AssociatedDocument` and `Navigable` use concepts introduced with that API.

## Avoiding implementing Navigation API

![image](https://github.com/user-attachments/assets/7303748f-6d38-4450-8537-03c60471f36a)

> To get the node navigable of a [node](https://dom.spec.whatwg.org/#interface-node) node, return the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document) is node's [node document](https://dom.spec.whatwg.org/#concept-node-document), or null if there is no such [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable).

And...

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s active document is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document).

Where "active session history entry" is a concept of the `NavigationAPI`.

Implementing Navigation API would biting off too much given it's size.

To avoid tying the implementation of `Navigable` to `Navigation API` it will be necessary to use another method to determine `Document` without either `DocumentState` or `SessionHistoryEntry` until `Navigable` exists in Servo.

### DocumentState's `target_name`

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s target name is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document-state)'s [navigable target name](https://html.spec.whatwg.org/multipage/browsing-the-web.html#document-state-nav-target-name).

This would make sense as a property of `Navigable` for the initial implementation.

Where the spec references `DocumentState` we could instead assume this to be referencing a `Document` initially. This would mean the above sentence would be interpreted as `Navigable's Document`.

This would reduce the required components down to something which the Navigation API could be added to later:

![image](https://github.com/user-attachments/assets/7eb29639-c0a5-4001-93ab-60f429cbec7c)

## Creation / initialisation of a new `Navigable`:

[Creation](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-traversable) of `Navigable`s happens via:

> To create a new top-level traversable given a [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)-or-null opener, a string targetName, and an optional [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) openerNavigableForWebDriver

> To initialize the navigable [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) navigable, given a [document state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#document-state-2) documentState and an optional [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)-or-null parent (default null):

An initial implementation of `Navigable` could ignore references to `SessionHistoryEntry` and assume `DocumentState` is a reference to its `[Document]`.

A parent `Navigable` would still valid.

This holds for:

> To get the top-level traversable of a [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) inputNavigable ...

 


---

### How does Servo's implementation differ from the spec?

TODO

### What are Navigables relationships with `Document` and `BrowsingContext`?

TODO:

Need to understand common algorithms in the Spec where we have `Document` and are asked to get `Document's Navigable` or similar.