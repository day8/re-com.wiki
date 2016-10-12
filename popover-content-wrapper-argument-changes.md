## `popover-content-wrapper` Argument Changes

In re-com `0.10.0` we simplified the argument handling for building popovers (amongst other changes).

Previously, you needed to specify the `showing?` and `position` 

First, create an event handler like this:
```clj
[popover-anchor-wrapper
  :showing? showing?
  :position :right-below
  :anchor   [button
             :label    "click me"
             :on-click #(swap! showing? not)]
  :popover  [popover-content-wrapper
             :showing?  showing?
             :position  :right-below
             :on-cancel cancel-fn
             :body      "Popover body text"]]
```
