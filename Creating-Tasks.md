# Completable Future

```clojure
(import '(java.util.concurrent Executor CompletableFuture)
        '(missionary.impl Thunk))

(defn cf->task
  [^CompletableFuture cf ^Executor ex]
  (fn [success failure]
    (.handleAsync
     cf
     (reify java.util.function.BiFunction
       (apply [_ r e]
         (if (instance? Exception e)
           (failure e)
           (success r))))
     ex)
    (fn [] (.cancel cf true))))

(defn success! [res] (println 'yay! res))
(defn fail! [e] (println 'Error! (ex-message e)))

(let [cf (CompletableFuture.)
      t (cf->task cf Thunk/cpu)]
  (t success! fail!)
  (.complete cf 2))

(let [cf (CompletableFuture.)
      t (cf->task cf Thunk/cpu)]
  (t success! fail!)
  (.completeExceptionally cf (Exception. "failed!")))
```