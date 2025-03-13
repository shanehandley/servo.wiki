# Discussion for implementation of `Navigable` in Servo.

[Initial zulip discussion](https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Navigation.20API).

A brief overview of the Spec's definition of `Navigable` and how it relates to existing Servo components.

---

## Navigables

Introduced in https://github.com/whatwg/html/pull/6315

> This monster completely rewrites everything to do with navigation and traversal.

> It introduces the "navigable" and "traversable navigable" concepts, which take on many of the roles that browsing contexts previously did, but better.

### Structure in the Spec

> A browsing context is a programmatic representation of a series of documents, multiple of which can *live within* a single [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)....

The suggestion that BC's "live within" Navigables is odd - the relationship is a little murky.

> A [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s top-level traversable is its [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#active-document)'s [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable)'s [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-top).

Where the top-level traversable (traversable == traversable `Navigable`) is the ancestor Navigable without a parent.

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

These suggests a Set/HashMap of `Navigable`s that can be queried. [Ladybird does this](https://github.com/LadybirdBrowser/ladybird/blob/868981a46b541b25f290d04b6b0836d2f6a06f06/Libraries/LibWeb/DOM/Node.cpp#L378), using a [HashTable of `Navigables`](https://github.com/LadybirdBrowser/ladybird/blob/868981a46b541b25f290d04b6b0836d2f6a06f06/Libraries/LibWeb/HTML/Navigable.cpp#L78) on which they can [query](https://github.com/LadybirdBrowser/ladybird/blob/868981a46b541b25f290d04b6b0836d2f6a06f06/Libraries/LibWeb/HTML/Navigable.cpp#L176) using a document reference.

Rather than a global pool of navigables, creation of any new Navigables should be within the same browsing context group, limiting the potential matches when performing things like [find a navigable by target name](https://html.spec.whatwg.org/multipage/document-sequences.html#find-a-navigable-by-target-name).

This is murky because this set of Navigables must live somewhere, and be accessible where a process requires [choosing a navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#the-rules-for-choosing-a-navigable). This is currently referenced from:

- [Following Hyperlinks](https://html.spec.whatwg.org/multipage/links.html#following-hyperlinks-2) (Step 7)
- [Form Submission](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#form-submission-algorithm:the-rules-for-choosing-a-navigable) (Step 22)
- [Opening and closing windows](https://html.spec.whatwg.org/multipage/nav-history-apis.html#apis-for-creating-and-navigating-browsing-contexts-by-name:the-rules-for-choosing-a-navigable)

---

However the following step related to determing `Navigable`' active document...

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s active document is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document).

...feels troublesome. Independent of the implementation of the Navigation API (which does not need to happen alongside `Navigable`) if Navigable is directly related to a `Document` DOM object, this indicates to me that `Navigable` would need to be a DOM object, similar to `WindowProxy`.

This makes the "Pool" of Navigables limited in where it is stored, since as DOM objects they should not exists "beyond" WindowProxy, ruling out `Constellation` or within a `BrowsingContextGroup`.

This is troublesome [because](https://html.spec.whatwg.org/multipage/nav-history-apis.html#windowproxy):

> A WindowProxy is an exotic object that wraps a [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window) ordinary object, indirecting most operations through to the wrapped object. Each [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context) has an associated [WindowProxy](https://html.spec.whatwg.org/multipage/nav-history-apis.html#windowproxy) object. When the [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context) is [navigated](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate), the [Window](https://html.spec.whatwg.org/multipage/nav-history-apis.html#window) object wrapped by the [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)'s associated [WindowProxy](https://html.spec.whatwg.org/multipage/nav-history-apis.html#windowproxy) object is changed.

The language used here is confusing: The [navigate](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate) algorithm specifically states that "To navigate a navigable...".

And relative to `BrowsingContext`:

> A browsing context is a programmatic representation of a series of documents, multiple of which can live within a single [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable). Each [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context) has a corresponding [WindowProxy](https://html.spec.whatwg.org/multipage/nav-history-apis.html#windowproxy) object, as well as the following...

So the 'pool' of Navigables that can be queried needs to consider Navigables across multiple Browsing Context's. The potential use case here from a user perspective being that a tab can contain a link with a target referencing the `target_name` of another tab.

From https://github.com/whatwg/html/issues/4198#issuecomment-442082606:

> A browsing context group: 

> Holds a map of similar-origin window keys to agent clusters. A similar-origin window key is either (scheme, domain's registrable domain) or ("appropriate Spectre headers set", origin). (The second key is TBD, see https://github.com/whatwg/html/issues/3740 and https://github.com/whatwg/html/issues/4175.)

> Holds a set of top-level browsing contexts, with the constrain that there can be at most one non-auxiliary browsing context. New non-auxiliary browsing contexts (e.g., via rel=noopener and soon target=_blank) result in a new browsing context group.

> Is the scope for any name-based targating. (The actual lookup algorithm for names is still TBD, see https://github.com/whatwg/html/issues/313.)

..."Is the scope for any name-based targating" also suggests that this Navigable pool should live at the browsing context group level.

### DocumentState's `target_name`

> A [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s target name is its [active session history entry](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-active-history-entry)'s [document state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#she-document-state)'s [navigable target name](https://html.spec.whatwg.org/multipage/browsing-the-web.html#document-state-nav-target-name).

This would make sense as a direct property of `Navigable` for the initial implementation.

Where the spec references `DocumentState` we could instead assume this to be referencing a `Document` initially. This would mean the above sentence would be interpreted as `Navigable's Document`.

This would reduce the required components down to something which the Navigation API could be added to later:

![image](https://github.com/user-attachments/assets/7eb29639-c0a5-4001-93ab-60f429cbec7c)

## Creation / initialisation of a new `Navigable`:

[Creation](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-traversable) of `Navigable`s happens via:

> To create a new top-level traversable given a [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)-or-null opener, a string targetName, and an optional [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) openerNavigableForWebDriver

> To initialize the navigable [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) navigable, given a [document state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#document-state-2) documentState and an optional [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)-or-null parent (default null):

An initial implementation of `Navigable` could ignore references to `SessionHistoryEntry` and assume `DocumentState` is a reference to its `[Document]`.

A parent `Navigable` would still be valid.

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

### Implementation

#### Requirements:

1. Servo needs to store (where?) a list of navigables.
2. This list of navigables will need to be queried to support algorithms:
2.1: 

1. References to Navigation API should be sidestepped, but there should be consideration and abstractions that accomodate the implementation in the future.

### Spec references:

Referenced in:

[2.1.6 Plugins](https://html.spec.whatwg.org/multipage/infrastructure.html#plugins:navigable)

[4.2.3 The base element](https://html.spec.whatwg.org/multipage/semantics.html#the-base-element:navigable) [(2)](https://html.spec.whatwg.org/multipage/semantics.html#the-base-element:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/semantics.html#the-base-element:navigable-3)

[4.5.1 The a element](https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-a-element:navigable)

[4.6.2 Links created by a and area elements](https://html.spec.whatwg.org/multipage/links.html#links-created-by-a-and-area-elements:navigable)

[4.6.7.14 Link type "noopener"](https://html.spec.whatwg.org/multipage/links.html#link-type-noopener:navigable)

[4.8.5 The iframe element](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#the-iframe-element:navigable) [(2)](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#the-iframe-element:navigable-2)

[4.8.13 The area element](https://html.spec.whatwg.org/multipage/image-maps.html#the-area-element:navigable)

[4.10.3 The form element](https://html.spec.whatwg.org/multipage/forms.html#the-form-element:navigable)

[4.10.5 The input element](https://html.spec.whatwg.org/multipage/input.html#the-input-element:navigable)

[4.10.6 The button element](https://html.spec.whatwg.org/multipage/form-elements.html#the-button-element:navigable)

[6.4.2 Processing model](https://html.spec.whatwg.org/multipage/interaction.html#user-activation-processing-model:navigable)

[6.6.4 Processing model](https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable) [(2)](https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable-5)

[6.6.5 Sequential focus navigation](https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation:navigable) [(2)](https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation:navigable-2)

[6.6.6 Focus management APIs](https://html.spec.whatwg.org/multipage/interaction.html#focus-management-apis:navigable)

[6.11.5 Processing model](https://html.spec.whatwg.org/multipage/dnd.html#drag-and-drop-processing-model:navigable)

[7.1.4.2 Embedder policy checks](https://html.spec.whatwg.org/multipage/browsers.html#embedder-policy-checks:navigable)

[7.2.2 The Window object](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-window-object:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-window-object:navigable-2)

[7.2.2.1 Opening and closing windows](https://html.spec.whatwg.org/multipage/nav-history-apis.html#apis-for-creating-and-navigating-browsing-contexts-by-name:navigable)

[7.2.2.3 Named access on the Window object](https://html.spec.whatwg.org/multipage/nav-history-apis.html#named-access-on-the-window-object:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#named-access-on-the-window-object:navigable-2)

[7.2.4 The Location interface](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-location-interface:navigable)

[7.2.6.1 Introduction](https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api-intro:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api-intro:navigable-2)

[7.2.6.6 The history entry list](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-history-entry-list:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-history-entry-list:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-history-entry-list:navigable-3)

[7.2.6.7 Initiating navigations](https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api-initiating-navigations:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api-initiating-navigations:navigable-2)

[7.2.6.8 Ongoing navigation tracking](https://html.spec.whatwg.org/multipage/nav-history-apis.html#ongoing-navigation-tracking:navigable) [(2)](https://html.spec.whatwg.org/multipage/nav-history-apis.html#ongoing-navigation-tracking:navigable-2)

[7.3 Infrastructure for sequences of documents](https://html.spec.whatwg.org/multipage/document-sequences.html#infrastructure-for-sequences-of-documents:navigable)

[7.3.1 Navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-6) [(7)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-7) [(8)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-8) [(9)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-9) [(10)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-10) [(11)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-11) [(12)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigables:navigable-12)

[7.3.1.1 Traversable navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#traversable-navigables:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#traversable-navigables:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-sequences.html#traversable-navigables:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/document-sequences.html#traversable-navigables:navigable-4)

[7.3.1.2 Top-level traversables](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversables:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversables:navigable-2)

[7.3.1.3 Child navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-6) [(7)](https://html.spec.whatwg.org/multipage/document-sequences.html#child-navigables:navigable-7)

[7.3.1.4 Jake diagrams](https://html.spec.whatwg.org/multipage/document-sequences.html#jake-diagrams:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#jake-diagrams:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-sequences.html#jake-diagrams:navigable-3)

[7.3.1.5 Related navigable collections](https://html.spec.whatwg.org/multipage/document-sequences.html#related-navigable-collections:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#related-navigable-collections:navigable-2)

[7.3.1.7 Navigable target names](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-6) [(7)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-7) [(8)](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-target-names:navigable-8)

[7.3.2 Browsing contexts](https://html.spec.whatwg.org/multipage/document-sequences.html#windows:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-sequences.html#windows:navigable-2)

[7.3.3 Fully active documents](https://html.spec.whatwg.org/multipage/document-sequences.html#fully-active-documents:navigable)

[7.4 Navigation and session history](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-and-session-history:navigable-6)

[7.4.1.2 Document state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#document-state:navigable)

[7.4.1.3 Centralized modifications of session history](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#centralized-modifications-of-session-history:navigable-6)

[7.4.1.4 Low-level operations on session history](https://html.spec.whatwg.org/multipage/browsing-the-web.html#low-level-operations-on-session-history:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#low-level-operations-on-session-history:navigable-2)

[7.4.2 Navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigating-across-documents:navigable)

[7.4.2.1 Supporting concepts](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-supporting-concepts:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-supporting-concepts:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigation-supporting-concepts:navigable-3)

[7.4.2.2 Beginning navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#beginning-navigation:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#beginning-navigation:navigable-2)

[7.4.2.3.1 The usual cross-document navigation case](https://html.spec.whatwg.org/multipage/browsing-the-web.html#the-usual-cross-document-navigation-case:navigable)

[7.4.2.3.2 The javascript: URL special case](https://html.spec.whatwg.org/multipage/browsing-the-web.html#the-javascript:-url-special-case:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#the-javascript:-url-special-case:navigable-2)

[7.4.2.3.3 Fragment navigations](https://html.spec.whatwg.org/multipage/browsing-the-web.html#scroll-to-fragid:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#scroll-to-fragid:navigable-2)

[7.4.2.3.4 Non-fetch schemes and external software](https://html.spec.whatwg.org/multipage/browsing-the-web.html#non-fetch-schemes-and-external-software:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#non-fetch-schemes-and-external-software:navigable-2)

[7.4.2.4 Preventing navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#preventing-navigation:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#preventing-navigation:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#preventing-navigation:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#preventing-navigation:navigable-4)

[7.4.2.5 Aborting navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#aborting-navigation:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#aborting-navigation:navigable-2)

[7.4.3 Reloading and traversing](https://html.spec.whatwg.org/multipage/browsing-the-web.html#reloading-and-traversing:navigable)

[7.4.5 Populating a session history entry](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#populating-a-session-history-entry:navigable-6)

[7.4.6.1 Updating the traversable](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable) [(2)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-6) [(7)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-7) [(8)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-8) [(9)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-9) [(10)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-10) [(11)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-11) [(12)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-12) [(13)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-13) [(14)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-14) [(15)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-15) [(16)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-16) [(17)](https://html.spec.whatwg.org/multipage/browsing-the-web.html#updating-the-traversable:navigable-17)

[7.4.6.5 Persisted history entry state](https://html.spec.whatwg.org/multipage/browsing-the-web.html#persisted-user-state-restoration:navigable)

[7.5.7 Loading a document for inline content that doesn't have a DOM](https://html.spec.whatwg.org/multipage/document-lifecycle.html#read-ua-inline:navigable)

[7.5.11 Aborting a document load](https://html.spec.whatwg.org/multipage/document-lifecycle.html#aborting-a-document-load:navigable)

[7.6 The `X-Frame-Options` header](https://html.spec.whatwg.org/multipage/document-lifecycle.html#the-x-frame-options-header:navigable)

[7.8 Browser user interface considerations](https://html.spec.whatwg.org/multipage/document-lifecycle.html#nav-traversal-ui:navigable) [(2)](https://html.spec.whatwg.org/multipage/document-lifecycle.html#nav-traversal-ui:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/document-lifecycle.html#nav-traversal-ui:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/document-lifecycle.html#nav-traversal-ui:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/document-lifecycle.html#nav-traversal-ui:navigable-5)

[8.1.7.3 Processing model](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable) [(2)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-4) [(5)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-5) [(6)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-6) [(7)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-7) [(8)](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model:navigable-8)

[8.9.1.4 Custom scheme handlers: the registerProtocolHandler() method](https://html.spec.whatwg.org/multipage/system-state.html#custom-handlers:navigable)

[10.2.3 The worker's lifetime](https://html.spec.whatwg.org/multipage/workers.html#the-worker's-lifetime:navigable)

[12.3.1 User tracking](https://html.spec.whatwg.org/multipage/webstorage.html#user-tracking:navigable)

[15.3.2 The page](https://html.spec.whatwg.org/multipage/rendering.html#the-page:navigable) [(2)](https://html.spec.whatwg.org/multipage/rendering.html#the-page:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/rendering.html#the-page:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/rendering.html#the-page:navigable-4)

[15.7.1 Links, forms, and navigation](https://html.spec.whatwg.org/multipage/rendering.html#links,-forms,-and-navigation:navigable) [(2)](https://html.spec.whatwg.org/multipage/rendering.html#links,-forms,-and-navigation:navigable-2)

[Elements](https://html.spec.whatwg.org/multipage/indices.html#elements-3:navigable)

[Attributes](https://html.spec.whatwg.org/multipage/indices.html#attributes-3:navigable) [(2)](https://html.spec.whatwg.org/multipage/indices.html#attributes-3:navigable-2) [(3)](https://html.spec.whatwg.org/multipage/indices.html#attributes-3:navigable-3) [(4)](https://html.spec.whatwg.org/multipage/indices.html#attributes-3:navigable-4)

[Events](https://html.spec.whatwg.org/multipage/indices.html#events-2:navigable)

Target should reference a `Navigable`

https://html.spec.whatwg.org/multipage/semantics.html#attr-base-target

> The [base](https://html.spec.whatwg.org/multipage/semantics.html#the-base-element) element allows authors to specify the [document base URL](https://html.spec.whatwg.org/multipage/urls-and-fetching.html#document-base-url) for the purposes of parsing [URLs](https://url.spec.whatwg.org/#concept-url), and the name of the default [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) for the purposes of [following hyperlinks](https://html.spec.whatwg.org/multipage/links.html#following-hyperlinks-2). The element does not [represent](https://html.spec.whatwg.org/multipage/dom.html#represents) any content beyond this information.

> The target attribute, if specified, must contain a [valid navigable target name or keyword](https://html.spec.whatwg.org/multipage/document-sequences.html#valid-navigable-target-name-or-keyword), which specifies which [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) is to be used as the default when [hyperlinks](https://html.spec.whatwg.org/multipage/links.html#hyperlink) and [forms](https://html.spec.whatwg.org/multipage/forms.html#the-form-element) in the [Document](https://html.spec.whatwg.org/multipage/dom.html#document) cause [navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate).

https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-a-element:navigable

> [target](https://html.spec.whatwg.org/multipage/links.html#attr-hyperlink-target) — [Navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) for [hyperlink](https://html.spec.whatwg.org/multipage/links.html#hyperlink) [navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate)

https://html.spec.whatwg.org/multipage/links.html#links-created-by-a-and-area-elements:navigable

> The target attribute, if present, must be a [valid navigable target name or keyword](https://html.spec.whatwg.org/multipage/document-sequences.html#valid-navigable-target-name-or-keyword). It gives the name of the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) that will be used. User agents use this name when [following hyperlinks](https://html.spec.whatwg.org/multipage/links.html#following-hyperlinks-2).

https://html.spec.whatwg.org/multipage/iframe-embed-object.html#the-iframe-element:navigable

> If the [inclusive ancestor navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#inclusive-ancestor-navigables) of element's [node navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#node-navigable) contains a [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document)'s [URL](https://dom.spec.whatwg.org/#concept-document-url) [equals](https://url.spec.whatwg.org/#concept-url-equals) url with [exclude fragments](https://url.spec.whatwg.org/#url-equals-exclude-fragments) set to true, then return null.

https://html.spec.whatwg.org/multipage/iframe-embed-object.html#the-iframe-element:navigable-2

This relates to sandboxing, which is not yet implemented.

> the [allow-top-navigation](https://html.spec.whatwg.org/multipage/browsers.html#attr-iframe-sandbox-allow-top-navigation) keyword allows the content to [navigate](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate) its [traversable navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-traversable);

https://html.spec.whatwg.org/multipage/image-maps.html#the-area-element:navigable

> [target](https://html.spec.whatwg.org/multipage/links.html#attr-hyperlink-target) — [Navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) for [hyperlink](https://html.spec.whatwg.org/multipage/links.html#hyperlink) [navigation](https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate)

Target... along with: https://html.spec.whatwg.org/multipage/forms.html#the-form-element:navigable, https://html.spec.whatwg.org/multipage/input.html#the-input-element:navigable and https://html.spec.whatwg.org/multipage/form-elements.html#the-button-element:navigable

https://html.spec.whatwg.org/multipage/interaction.html#user-activation-processing-model:navigable

> [Extend](https://infra.spec.whatwg.org/#list-extend) windows with the [active window](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-window) of each of document's [descendant navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#descendant-navigables), filtered to include only those [navigables](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) whose [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document)'s [origin](https://dom.spec.whatwg.org/#concept-document-origin) is [same origin](https://html.spec.whatwg.org/multipage/browsers.html#same-origin) with document's [origin](https://dom.spec.whatwg.org/#concept-document-origin).

https://html.spec.whatwg.org/multipage/interaction.html#focus-processing-model:navigable

> To get the focusable area for a focus target that is either an element that is not a [focusable area](https://html.spec.whatwg.org/multipage/interaction.html#focusable-area), or is a [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable), given an optional string focus trigger (default "other"), run the first matching set of steps from the following list:

> If focus target is a [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) Return the [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable)'s [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document).

> If focus target is a [navigable container](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-container) with a non-null [content navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#content-navigable) Return the [navigable container](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable-container)'s [content navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#content-navigable)'s [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document).

Google Chrome discussions on Browsing Context Groups and switching: https://docs.google.com/document/d/1jSOhWc2Uo8g8Wcb94YWQcf6SJgN_Rul6ih4Qt5HelE8/edit?tab=t.0