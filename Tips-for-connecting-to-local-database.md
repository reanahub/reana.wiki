## Contents

1. <a href="#Port-Forwarding">Port Forwarding</a>
2. <a href="#Connection-Details">Connection Details</a>
3. <a href="#Schema-Information">Schema Information</a>

When working with REANA locally, you may need to connect to a local database. Here are some tips on how to do that:

## 1. Port Forwarding

Use `kubectl port-forward` to forward a local port to the database service's port. Replace `<external port>` with the desired local port:

```console
kubectl port-forward service/reana-db <external port>:5432
```

## 2. Connection Details

To connect to the database, use the following connection details:

- **Host:** localhost
- **Port:** `<external port>` (the port you specified in the port forwarding command)
- **Username:** reana
- **Password:** reana
- **Database Name:** reana

## 3. Schema Information

The database tables are not in the default schema but are located in the `_reana` schema. When writing SQL queries or accessing the tables, make sure to specify the schema.

Example:

```sql
SELECT * FROM _reana.my_table;
```

These tips should help you connect to the local database. If you encounter any issues or have further questions, please seek assistance from the REANA community.