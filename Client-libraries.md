Currently there is only client libraries written in Go.  We plan on providing client libraries in other languages, most likely starting with Python.

# Go Client API
The Go client library is available by importing: 

```go
import (
    client "github.com/heketi/heketi/client/api/go-client"
)
```

Here is an example of how to get the cluster list using the client library:

```go
    heketi := client.NewClient("http://localhost:8080", "", "")
    list, err := heketi.ClusterList()
    if err != nil {
        return err
    }

    // Make sure to import 'strings'
    output := strings.Join(list.Clusters, "\n")

    // Make sure to import 'fmt'
    fmt.Fprintf(stdout, "Clusters:\n%v\n", output)
```

For more example, please take a look at the [command line client](https://github.com/heketi/heketi/tree/master/client/cli/go/commands).