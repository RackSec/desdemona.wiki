desdemona is an open source project and welcomes developers to join in. See [`CONTRIBUTING.md`][contributing] to get started.

[contributing]: https://github.com/RackSec/desdemona/blob/master/CONTRIBUTING.md

# Front-end development

## Stack

The front-end specific parts rely on [Om (Next)][om], a ClojureScript interface to ReactJS.

[om]: https://github.com/omcljs/om/

## Environment

### Running the UI in development

Typically, front-end development happens through [figwheel][figwheel]. This tool gives you automatic code reloading when you're editing code or stylesheets, and automatically gives you a REPL that your editor can use. To run it, just run `lein figwheel`. It will show you something like:

```
$ lein figwheel
Figwheel: Starting server at http://localhost:3449
Figwheel: Watching build - dev
Compiling "resources/ui/js/main.js" from ["src"]...
Successfully compiled "resources/ui/js/main.js" in 1.252 seconds.
Launching ClojureScript REPL for build: dev
Figwheel Controls:
          (stop-autobuild)                ;; stops Figwheel autobuilder
          (start-autobuild [id ...])      ;; starts autobuilder focused on optional ids
          (switch-to-build id ...)        ;; switches autobuilder to different build
          (reset-autobuild)               ;; stops, cleans, and starts autobuilder
          (reload-config)                 ;; reloads build config and resets autobuild
          (build-once [id ...])           ;; builds source one time
          (clean-builds [id ..])          ;; deletes compiled cljs target files
          (print-config [id ...])         ;; prints out build configurations
          (fig-status)                    ;; displays current state of system
  Switch REPL build focus:
          :cljs/quit                      ;; allows you to switch REPL to another build
    Docs: (doc function-name-here)
    Exit: Control+C or :cljs/quit
 Results: Stored in vars *1, *2, *3, *e holds last exception object
Prompt will show when Figwheel connects to your application
```

Follow the instructions by navigating a browser to `http://localhost:3449` and you should see the desdemona UI in development mode. Once you do, and you go back to the terminal where you ran `lein figwheel`, you'll see a ClojureScript REPL:

```
To quit, type: :cljs/quit
cljs.user=>
```

You can test that you're talking directly to the browser by evaluating an expression such as `(js/alert "Hello from the terminal!")`, which should cause an alert dialog box in the browser.

[figwheel]: https://github.com/bhauman/lein-figwheel
