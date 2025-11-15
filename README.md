## Creating a Scroll-Linked Progress Bar

A scroll-linked animation creates effects, such as a progress bar, that are tied directly to the scroll position of the page.

This is achieved by using the `ScrollTimeline` interface. An animation is created (e.g., animating `scaleX` from 0 to 1), but instead of using the default time-based `DocumentTimeline`, it is passed a `ScrollTimeline` instance.

The element (the bar) is styled with `position: sticky` to keep it visible and an initial `scaleX(0)` to hide it before any scrolling occurs.

As the user scrolls down, the animation advances. Scrolling to the top of the page sets the animation to its start, and scrolling to the bottom sets it to its end. If the user scrolls up, the animation runs in reverse.

Note: The `ScrollTimeline` API is not supported in all browsers; compatibility must be checked.