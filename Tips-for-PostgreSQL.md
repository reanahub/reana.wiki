## Contents

1. <a href="#Accessing-the-database">Accessing the database</a>
2. <a href="#Exploring-database-structure">Exploring database structure</a>
3. <a href="#Port-forwarding">Port forwarding</a>

### Accessing the database

To access the database and run SQL queries, you can use the following command:

```bash
kubectl exec -i -t deployment/reana-db -- psql -U reana
```

This command opens a PostgreSQL command-line interface (CLI) session as the reana user within the reana database. You can now execute SQL queries directly in the terminal.

### Exploring database structure
You can use the `\dt` command within the PostgreSQL CLI to list all tables and their associated schemas. This is helpful for exploring the database's structure and identifying the tables you need to work with.

```bash
reana=# \dt
```

REANA's database tables are not located in the default schema. They are located in the `__reana` schema. To explore this schema, use the `\dt` command like this:

```bash
reana=# \dt __reana.*
```

### Port forwarding

Port forwarding is not typically required for simple PostgreSQL CLI access, but it can be useful when you want to access the PostgreSQL database using local tools or applications such as DataGrip. Here's how to set up port forwarding:

#### Forward a local port
Use `kubectl port-forward` to forward a local port to the database service's port. Replace `<local port>` with the desired local port:

```bash
kubectl port-forward service/reana-db <local port>:5432
```

#### Connection details
When connecting to the database via port forwarding, use the following connection details:

| Property            | Value                      |
|---------------------|----------------------------|
| Host                | localhost                  |
| Port                | `<local port>` (the port you specified in the port forwarding command) |
| Username            | reana                      |
| Database            | reana                      |

You can omit specifying a password when connecting locally through port forwarding.