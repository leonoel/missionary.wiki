## core.async channel flow
```clojure
  (defn forever [task]
    (m/ap (m/? (m/?> (m/seed (repeat task))))))

  (defn- take! [chan]
    (m/via
     m/blk
     (let [r (async/<!! chan)]
       (if r
         r
         (throw (ex-info "take cancelled, channel closed" {:cancelled? true}))))))

  (defn channel-flow [ch-recv]
    (forever (take! ch-recv)))

  (comment
    (def ch (async/chan))
    (def cancel ((m/reduce println (m/ap (m/?> (channel-flow ch))))
                 println println))
    (async/put! ch "new val 1") ;; prints "nil new val 1"
    (async/put! ch "new val 2") ;; prints "nil new val 2"
    (async/close! ch)  ;; exception - take cancelled, channel closed
    ;; OR
    (cancel) ;; java.lang.InterruptedException
    )
```