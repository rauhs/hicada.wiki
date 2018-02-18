```clojure
(def p (insta/parser "
span = token*
<token> = b | i | u | string
b = <'*'> token* <'*'>
i = <'/'> token* <'/'>
u = <'_'> token* <'_'>
<string> = #'[^*/_]+'"))

(defn md
  [& xs]
  (p
    (apply str
           (mapv
             (fn [x]
               (if (seq? x)
                 (eval x)
                 x))
             xs))))

(md "foo *bar* _baz_ /*cursive*/ "
  "some other")
```