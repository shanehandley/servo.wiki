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

And https://html.spec.whatwg.org/multipage/nav-history-apis.html#window-navigable:

> A [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window)'s navigable is the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document) is the [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window)'s [associated Document](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-document-window)'s, or null if there is no such [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable).

These suggests a Set/HashMap of `Navigable`s that can br queried. [Ladybird does this](https://github.com/LadybirdBrowser/ladybird/blob/master/Libraries/LibWeb/DOM/Node.cpp#L373), using a [HashTable of `Navigables`](https://github.com/LadybirdBrowser/ladybird/blob/master/Libraries/LibWeb/HTML/Navigable.cpp#L78) on which they can [query](https://github.com/LadybirdBrowser/ladybird/blob/master/Libraries/LibWeb/HTML/Navigable.cpp#L176) using a document reference.

However the following step related to determing `Navigable`' active document...

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s active document is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document).

...is very much linked to the Navigation API, which would biting off too much given it's size.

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

Examples of how `Navigable` is accessed from difference contexts:

https://html.spec.whatwg.org/multipage/document-sequences.html#related-navigable-collections

---

Window: A [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window)'s navigable is the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document) is the [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window)'s [associated Document](https://html.spec.whatwg.org/multipage/nav-history-apis.html#concept-document-window)'s, or null if there is no such [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable).

Browsing Context: A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s top-level traversable is its [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#active-document)'s [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable)'s [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-top)

---

Misc interesting tidbits:

[Opening and closing windows](https://html.spec.whatwg.org/multipage/nav-history-apis.html#apis-for-creating-and-navigating-browsing-contexts-by-name)

- [The window open steps](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window-open-steps):

> Let targetNavigable and windowType be the result of applying [the rules for choosing a navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#the-rules-for-choosing-a-navigable) given target, sourceDocument's [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable), and noopener.

[The rules for choosing a navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#the-rules-for-choosing-a-navigable)

- [DOM Window close()](https://html.spec.whatwg.org/multipage/nav-history-apis.html#dom-window-close)

> Let thisTraversable be [this](https://webidl.spec.whatwg.org/#this)'s [navigable](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window-navigable).

> If thisTraversable is not a [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversable), then return.

> Let browsingContext be thisTraversable's [active browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-bc).

- [DOM top()](https://html.spec.whatwg.org/multipage/nav-history-apis.html#dom-top)

---

...many many more, but it is accessed from many directions, wither by requesting `Navigable`'s WindowProxy, Document's `Navigable` ([or inclusive descendant Navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#inclusive-descendant-navigables)), `Navigable`'s `BrowsingContext`, etc...

### Status

Given my current understanding of the interactions within `Script` it's difficult for me to visualise where the `Navigable` component would exist, especially given that it seems to impact so many core components with as `BrowsingContext`, `WindowProxy` and `Document` - the boundary between DOM (Document) and `BrowsingContext` and is unclear to me.

I will need to get better informed to progress this forward - A useful outcome of this might be improving the current [architecture documentation](https://book.servo.org/architecture/script.html) in the Book.