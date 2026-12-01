# gpui-pre-macos 0.3.8 patches

Upstream: crates.io `gpui-pre-macos 0.3.8`. Wired in via `[patch.crates-io]` in the root `Cargo.toml`.

## Changed files

| File | Change | Why |
|---|---|---|
| `src/window.rs` | `Drop for MacWindow` drops the accesskit `SubclassingAdapter` in the close task, after the window closed and once the content view is no longer key-value observed (`key_value_observed`), instead of first thing in `drop` | On a Mac with a Touch Bar, AppKit's Touch Bar finder KVO-observes the content view's `nextResponder`. Dropping the adapter resets the view's class with `object_setClass`, which discards that observation; when the finder removes it after the window closes, AppKit throws "Cannot remove an observer `_NSTouchBarFinderObservation` ... because it is not registered" and the app aborts (closing the call window, a notification) |
