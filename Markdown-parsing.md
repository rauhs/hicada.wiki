An example how to use simple markdown in hicada:

```clojure
(def p (insta/parser "
span = token*
<token> = b | i | u | string
b = <'*'> token* <'*'>
i = <'/'> token* <'/'>
u = <'_'> token* <'_'>
<string> = #'[^*/_]+'"))

(defn compile-md
  [xs]
  (let [magic "%!%!%"
        hicc (p (apply str
                       (map
                         (fn [x]
                           (if (string? x)
                             x
                             (str magic x magic)))
                         xs)))]
    (walk/postwalk
      (fn [x]
        (if (string? x)
          (->> (str/split x (re-pattern magic))
               (map-indexed (fn [i x]
                              (if (even? i)
                                x
                                (read-string x))))
               (remove #(if (string? %) (empty? %) false))
               first)
          x))
      hicc)))


(hicada/compile
  '[:*md* {:style {:margin-left "8px"}}
    "foo *bar* _baz_ /*cursive*/ "
    "*" some-var "*"
    "some other"]
  {}
  {:*md* (fn [_ attrs & children]
           (if (map? attrs)
             [:span attrs (rest (compile-md children))]
             [:span {} (rest (compile-md (cons attrs children)))]))})
```