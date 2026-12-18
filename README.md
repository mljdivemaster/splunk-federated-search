# Splunk federated search demo

A Docker Compose lab with two Splunk search heads, for trying out federated search. The federated search head (FSH) searches data that lives on a remote search head (RSH) and correlates it with its own data.

![Overview](Overview.jpg)

## Start the lab

```
SPLUNK_PASSWORD=<your password> docker-compose up -d
```

| Container | Role | Web UI | Management port |
|---|---|---|---|
| `fsh` | Federated search head | http://localhost:8001 | 8090 |
| `rsh` | Remote search head | http://localhost:8002 | 8091 |

Both containers use `splunk/splunk:latest`. Set `SPLUNK_IMAGE` to pin a specific Splunk version.

## Set up federated search

Follow [Set_up_federated_search.md](Set_up_federated_search.md). In short:

1. On RSH, create an index and a service account, and generate sample data.
2. On FSH, add RSH as a federated provider and map a federated index.
3. On FSH, run `index=federated:index2` to search the remote data, then correlate it with local data.

## Stop the lab

```
docker-compose down
```

This is a lab setup. The passwords in the guide are for the demo only.

## License

Apache 2.0, see [LICENSE](LICENSE).
