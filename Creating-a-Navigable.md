Based on [The rules for choosing a navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#the-rules-for-choosing-a-navigable) in later steps, after "If the user agent has been configured such that in this instance it will create a new [top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversable)"...

> 3. Let currentDocument be currentNavigable's [active document](https://html.spec.whatwg.org/multipage/document-sequences.html#nav-document).

We don't currently provide `currentNavigable` as an argument, but we can get the document from `self` (WindowProxy).

> 7. ...set chosen to the result of [creating a new top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-traversable) given null, targetName, and currentNavigable.

---

> To create a new top-level traversable given a [browsing context](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context)-or-null opener, a string targetName, and an optional [navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#navigable) openerNavigableForWebDriver

> If opener is null, then set document to the second return value of [creating a new top-level browsing context and document](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-browsing-context).

...leads to:

> If opener is null, then set document to the second return value of [creating a new top-level browsing context and document](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-browsing-context).

The `TopLevelBrowsingContextId` concept was [consumed](https://github.com/servo/servo/pull/35896) by `WebView` and will need to come back in order to support `Navigable`.

> Let group and document be the result of [creating a new browsing context group and document](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-browsing-context-group-and-document).

> 3. Let browsingContext and document be the result of [creating a new browsing context and document](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-browsing-context) with null, null, and group.

...back to [create a new top-level traversable](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-traversable) armed with our new document:

> 5. Let traversable be a new [traversable navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#traversable-navigable).

This is the construction of the new Navigable (Trversable Navigable). At this point we should be able to:

Asuming Constellation manages Navigables in terms of BC/BCG, it can operate on `NavigableProxy` instances, which are largely dumb structs, but organised within browsing context and groups. We can then:

- Tell constellation and its `NavigableManager` (or similar) that we are requesting a new Navigable.
- Constellation gets the BCid, TLBCid so it knows which browsing context is associated with the Navigable (it can change).
- Constellation returns a `NavigableId` which we use when constructing a new `DomRoot<Navigable>`
- We construct the `DomRoot<Navigable>` with `DocumentState`, then initialise it.

> 11. [Append](https://infra.spec.whatwg.org/#list-append) traversable to the user agent's [top-level traversable set](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversable-set).

This also needs to be in Constellation, and may be a responsibility if `NavigableManager`

> A user agent holds a top-level traversable set (a [set](https://infra.spec.whatwg.org/#ordered-set) of [top-level traversables](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversable)). These are typically presented to the user in the form of browser windows or browser tabs.

These are removed as part of Destroying a [Traversable Navigable](https://html.spec.whatwg.org/multipage/document-sequences.html#destroy-a-top-level-traversable):

> 5. [Remove](https://infra.spec.whatwg.org/#list-remove) traversable from the user agent's [top-level traversable set](https://html.spec.whatwg.org/multipage/document-sequences.html#top-level-traversable-set).

This component in Constellation might be a good place to start.

## Other places that Navigables are created

https://html.spec.whatwg.org/multipage/document-sequences.html#create-a-fresh-top-level-traversable which ends up in the [flow described](https://html.spec.whatwg.org/multipage/document-sequences.html#creating-a-new-top-level-traversable) above.

