In re-com `0.10.0` we simplified the argument handling for building popovers (amongst other changes).

Previously, you needed to specify the `showing?` and `position` arguments in both the `popover-anchor-wrapper` and the  `popover-content-wrapper` components.

`popover-anchor-wrapper` now "injects" these args at the end of the `popover-content-wrapper` component vector.

So far this is all backwards compatible. You can leave your versions of these args in `popover-content-wrapper` and they will be ignored in favour of the injected ones.

But you should remove them to avoid future confusion.

Here is a typical popover:
```clj
[popover-anchor-wrapper
  :showing? showing?
  :position :right-below
  :anchor   [button
             :label    "click me"
             :on-click #(swap! showing? not)]
  :popover  [popover-content-wrapper
             :showing?  showing?      ;; can now remove this
             :position  :right-below  ;; can now remove this
             :on-cancel cancel-fn
             :body      "Popover body text"]]
```

The breaking change comes in the case where, instead of providing `popover-content-wrapper` as the argument to `:popover`, you provide your own component (which ultimately returns `popover-content-wrapper`).

Like this:
```clj
(defn my-popover
  [showing? position cancel-fn]
  (let []  ;; local state goes here
    (fn [showing? position cancel-fn]
      [popover-content-wrapper
       :showing?         showing?
       :position         position
       :on-cancel        cancel-fn
       :body             [v-box ...]])))  ;; popover body markup goes here

[popover-anchor-wrapper
  :showing? showing?
  :position :right-below
  :anchor   [button
             :label    "click me"
             :on-click #(swap! showing? not)]
  :popover  [my-popover showing? :right-below cancel-fn]]  ;; showing? and position passed manually passed in
```

To get this arrangement working under the new version, you just need to adjust `my-popover` so that it no longer accepts `showing?` and `position` as positional args (no pun intended) but as keyword args (just like `popover-content-wrapper` itself).

Like this:
```clj
(defn my-popover
  [cancel-fn & {:keys [showing? position]}]  ;; changed showing? and position to be kw args
  (let []
    (fn [cancel-fn & {:keys [showing? position]}]
      [popover-content-wrapper
       :showing?         showing?
       :position         position
       :on-cancel        cancel-fn
       :body             [v-box ...]])))

[popover-anchor-wrapper
  :showing? showing?
  :position :right-below
  :anchor   [button
             :label    "click me"
             :on-click #(swap! showing? not)]
  :popover  [my-popover cancel-fn]]  ;; removed showing? and :right-below (they will be injected)
```
