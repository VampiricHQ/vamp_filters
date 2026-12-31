# vamp_filters

Parse a small set of public search fields into typed Blood values. The package has no dependencies, runtime effects or SQL generator. It uses the field and predicate spelling from [Ransack simple mode](https://activerecord-hackery.github.io/ransack/getting-started/simple-mode/). A rule grants exactly one [predicate](https://activerecord-hackery.github.io/ransack/getting-started/using-predicates/). Unknown fields and operators fail the whole request.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Define the allowed fields and map them to queries in the app.

Run in a generated Vampiric app with Blood 0.0.24 for the tagged release.

```sh
blood pkg add github:VampiricHQ/vamp_filters@v0.0.1
vamp check
vamp test
```

To use a local checkout, copy `package.blood` and `filters.blood` into `vendor/vamp_filters/` in the app. Add `"vendor/vamp_filters"` to the app's `workspace.blood` members and `Dep { name: "vamp_filters", caps: [] }` to its `package.blood` dependencies. Run `blood pkg lock`, then check and test the app.

## Choose a query contract

Pass the pairs from `http.parse_query_pairs` directly to `vamp_filters.parse`. A map would lose duplicate keys. Each filter accepts its flat name or the bracketed form, such as `q[title_cont]`. Submit one spelling per predicate.

| Rule | Flat parameter | Getter | Result when present |
| --- | --- | --- | --- |
| `.Contains("title")` | `title_cont` | `filters.contains("title")` | `str` |
| `.Equal("city")` | `city_eq` | `filters.equal("city")` | `str` |
| `.Flag("online")` | `online_eq` | `filters.flag("online")` | `bool` from `true`, `false`, `1` or `0` |
| `.AtLeast("seats")` | `seats_gteq` | `filters.at_least("seats")` | Inclusive `i64` lower bound |
| `.AtMost("seats")` | `seats_lteq` | `filters.at_most("seats")` | Inclusive `i64` upper bound |

Each getter returns an `Option`. The parser trims surrounding spaces and skips blank form values **after** checking the key and rejecting duplicates. Integers use canonical signed decimal notation. Inverted ranges fail in either order. `filters.pairs()` returns decoded bracketed keys and normalized values for links. Extra top-level controls such as `page` must be declared in `extras` and validated separately. They never appear in `filters.pairs()`.

## Filter an event list

This SQLite example uses [vamp_pagination](https://github.com/VampiricHQ/vamp_pagination) for numbered pages. It assumes the viewer may read published events in one organization. Get `org` from an authorized session. In `app/models/event.blood`, bind all input as data. SQLite's `instr` treats percent and underscore literally. The count and page share the same scope, even when search is empty. The fixed ordering ends with a unique ID.

```blood
@derive(sql.Row)
priv struct Event { id: i64, title: str }

priv fn event_scope(org: str, filters: vamp_filters.Filters) -> sql.Query {
    sql.where_all([
        sql"organization_id = $org AND published = 1",
        sql.opt(filters.contains("title"), |v| sql"instr(title, $v) > 0"),
        sql.opt(filters.equal("city"), |v| sql"city = $v"),
        sql.opt(filters.flag("online"), |v| sql"online = $v"),
        sql.opt(filters.at_least("seats"), |v| sql"seats >= $v"),
        sql.opt(filters.at_most("seats"), |v| sql"seats <= $v"),
    ])
}

priv fn event_count(scope: sql.Query) -> i64 needs { sql.Db } fails { sql.Error } {
    sql"SELECT COUNT(*) FROM events $scope".scalar<i64>()?
}

priv fn event_page(scope: sql.Query, page: vamp_pagination.Offset) -> Vec<Event>
    needs { sql.Db } fails { sql.Error } {
    sql"SELECT id, title FROM events $scope ORDER BY title, id
        LIMIT ${page.limit} OFFSET ${page.offset}".query_as<Event>()?
}
```

Pass `req.query()` to `events_index` in `app/controllers/events.blood`.

```blood
priv fn events_index(query: [u8], org: str) -> http.Response needs { sql.Db } {
    if query.len() > 4096 { return http.Response.status(400) }
    let raw = std.bytes.to_str(query) ?? return http.Response.status(400)
    let pairs = http.parse_query_pairs(raw) ?? return http.Response.status(400)
    let filters = vamp_filters.parse(pairs, [.Contains("title"), .Equal("city"),
        .Flag("online"), .AtLeast("seats"), .AtMost("seats")], extras: ["page"])
        ?? return http.Response.status(400)
    let scope = event_scope(org, filters)
    let total = event_count(scope) ?? return http.Response.status(500)
    let page = vamp_pagination.offset(pairs, total, limit: 20) ?? return http.Response.status(400)
    let rows = event_page(scope, page) ?? return http.Response.status(500)
    render_events(rows, page, filters)
}
```

Keep the active search in page links in `app/views/events.blood`.

```blood
priv fn render_events(rows: [Event], page: vamp_pagination.Offset, filters: vamp_filters.Filters) -> http.Response {
    let links = vamp_pagination.navigation(page.links, "/events", filters.pairs())
        ?? return http.Response.status(500)
    let items: Vec<html.Html> = []
    for row in rows { items.push(html"<li>${row.title}</li>") }
    http.Response.html(200, html"<ul>${html.Html.concat(items)}</ul>$links")
}
```

## Limits and behavior

* Rules and extras share a maximum of 32 names. Use 1–48 lowercase ASCII letters, digits and underscores, starting with a letter. Extra keys may not be `q` or collide with a predicate. A duplicate declaration or two types for the same `_eq` key yield `FilterError.Schema`.
* The parser accepts up to 32 decoded pairs and 4,096 total key and value bytes. Limits are 64 bytes per key, 256 bytes per filter value and 1,024 bytes per extra value. Cap the raw query before decoding too.
* Input failures use `FilterError.Limit`, `.Unknown`, `.Duplicate`, `.Value` or `.Range`. Filter values reject ASCII control bytes. No error includes a submitted value.
* Association traversal, grouped OR expressions, sorting and pagination remain outside the parser. Adding a rule also requires a corresponding model predicate and tests for permitted and denied rows.

Run `blood check && blood lint && blood test --engine native` in this package.
