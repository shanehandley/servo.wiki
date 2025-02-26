Discussion for implementation of `Navigable` in Servo.

[Initial zulip discussion](https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Navigation.20API).

## Initial thoughts

It will be useful to understand how Servo's implementation of the core concept of `BrowsingContext` aligns with the spec, since it is core so the spec language for `Navigable`.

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

This starts to leak into the naigation API:

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s top-level traversable is its [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#active-document)'s [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable)'s [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-top).

```mermaid
flowchart LR
    BrowsingContext --> ... --> AssociatedDocument --> NodeNavigable
```

> To get the node navigable of a [node](https://dom.spec.whatwg.org/#interface-node) node, return the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document) is node's [node document](https://dom.spec.whatwg.org/#concept-node-document), or null if there is no such [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable).

And...

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s active document is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document).

Where "active session history entry" is a concept of the `NavigationAPI`.

However to avoid tying the implementation of `Navigable` to `Navigation API` it may be necessary to use another method to determine `Document` until `Navigable` is stable and implemented.

This makes sense to me for the initial implementation - Declaring a skeleton `Navigable` but ensuring it exists in the correct place relative to `BrowsingContext` and `Document`.

---

### How does Servo's implementation differ from the spec?

TODO

### What are Navigables relationships with `Document` and `BrowsingContext`?

TODO:

Need to understand common algorithms in the Spec where we have `Document` and are asked to get `Document's Navigable` or similar.