## Configuration

### status_url.yaml

#### Required:

* **system**, name of the system, matching entry in hosts.yaml
* **url**, URL template, with `%host%` being matched against `hostname` in hosts.yaml

*Example:*

```yaml
- system: MySystem
  url: http://%host%:80/
```

#### Optional

**color**, system color from JSON payload
* either as string, key for system color value
* or as set of key value pairs
  * **json-path**, JSON path query as supported via [json-path](https://github.com/gga/json-path)
  * **green-value**, value indicating green status (default `green`)
  * **yellow-value**, value indicating yellow status (default `yellow`)

*Examples:*

```yaml
- color: status                      # to match {"status": "green"}
```

```yaml
- color:                             # to match {"statuses": [{"color": "healthy"}]}
    json-path: $.statuses[0].color
    green-value: "healthy"
    yellow-value: "warning"
```

**components**, component entries from JSON payload
* either as string, key for components
* or as set of key value pairs
  * **json-path**, JSON path query as supported via [json-path](https://github.com/gga/json-path)
  * **color**, color of component (can be key or key value pair as described above for system color, default `color`)
  * **name**, name of component (default `name`)
  * **message**, textual description of component/status (optional)

*Examples:*

```yaml
- components: subSystems      # to match {"subSystems": [{"name": "my sub system", "color": "green"}]}
```

```yaml
- components:                 # to match {"subSystems": [{"label": "my sub system", "status": "green", "description": "n/a"}]}
    json-path: $.subSystems
    color: "status"
    name: "label"
    message: "description"
```
