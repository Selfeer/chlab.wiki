# chlab

Run any ClickHouse build, immediately: a Docker image, a CI build artifact or just its commit
SHA, a `.deb`, or your own binary becomes a named, configured local cluster in seconds. Several
builds run side by side, so their behaviour can be compared directly.

Around the cluster, chlab starts what a real deployment talks to: S3 object storage, Iceberg
REST catalogs, Spark, and a proxy that makes storage slow or unavailable. Reproduction
directories turn a review finding into a check that runs on any build.

```bash
chlab up -c docker://clickhouse/clickhouse-server:25.3 -n lab --shards 2 --replicas 2 --seed
chlab query lab --all "SELECT count() FROM demo.events_local"
chlab rm lab -y
```

## Pages

- **[Usage Guide](Usage-Guide)**: every command and option, with examples.
- [README](https://github.com/Selfeer/chlab#readme): install and overview.
- [SPEC](https://github.com/Selfeer/chlab/blob/main/SPEC.md): design and the decisions behind it.
