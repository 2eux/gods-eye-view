- A pressed button no longer keeps a stale class name. `UiButton` tracked the
  previous `pressedClass` through a `computed` getter's second argument, which
  Vue never passes, so when a caller changed `pressedClass` the old name stayed
  on the button for good; it now remembers the last name in a ref and switches
  it off. The directive no longer carries a `getSSRProps` hook either: this is a
  client-side app, so there is no server markup to feed, and the hook only ran
  when a devtools re-render had no current instance, throwing and cutting that
  render pass short.
