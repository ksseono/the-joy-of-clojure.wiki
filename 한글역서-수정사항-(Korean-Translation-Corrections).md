
### 수정이 필요한 부분의 페이지 번호와 수정된 내용만 기재

###### p.390
```clojure
;; ClojureScript r1835 src/cljs/cljs/core.cljs line 492
(extend-type nil
  ICounted
  (-count [_] 0))
```

###### p.391 (예제 13.1)
```clojure
(extend-type goog.structs.LinkedMap
  cljs.core/ICounted
  (-count [m] (.getCount m)))
```

###### p.396 (예제 13.4)
```clojure
(defproject joy/music "1.0.0"
  :dependencies [[org.clojure/clojure "1.8.0"]
                   [org.clojure/clojurescript "1.7.228"]]
  :plugins [[lein-cljsbuild "1.1.3"]]
```

###### p.393
```clojure
(defproject joy/music "1.0.0"
     :dependencies [[org.clojure/clojure "1.8.0"]
                              [org.clojure/clojurescript "1.7.228"]])
```                              

###### p.257
```clojure
(defmethod compile-cmd [::osx "clang"] [m]
     (str "/usr/bin/" (get m :c-compiler)))
```

```clojure
(compile-cmd osx)
;=> "/usr/bin/cc"
```

###### p.287 (예제 10.3)
```clojure
move
```

###### 제일 뒷장 책 제목
‘클로저 프로그래밍의 즐거움'

###### p.334 (예제 11.5)
```clojure
;;=> 17
```