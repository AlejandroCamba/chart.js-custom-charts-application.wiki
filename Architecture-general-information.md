You will find that each folder wraps big interface related functionalities like the login, footer and the main two graphs (bandwidth and concurrent viewers).

```bash
app
+-- composite-graph-view
+-- footer
+-- login
+-- shared
    app.component.html
    app.component.scss
    .
    .
    .
```

Footer is located in a different folder because it wraps date picker functionality, if footer were only a graph it would be inside **_composite-graph-view_** as well.

Shared folder intends to store singleton services, constants, shared models, among others.

```bash
app
+-- composite-graph-view
|   +-- capacity-offload
|   +-- concurrent-viewers
|   +-- composite-graph-view.component.html
|   +-- composite-graph-view.component.scss
|   +-- composite-graph-view.component.ts
+-- footer
+-- login
+-- shared
    app.component.html
    app.component.scss
    .
    .
    .
```

Folders respect parent/child relations, meaning that all folders are childs of ```bash app.component.ts```, and all folders within ```bash composite-graph-view``` are childs of composite-graph-view.component.ts and so on.