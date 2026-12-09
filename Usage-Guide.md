Everything chlab can do, command by command, with examples. Every command also has `--help`.

## Contents

1. [Installing](#1-installing)
2. [Core ideas](#2-core-ideas)
3. [Builds: what you can run](#3-builds-what-you-can-run)
4. [Launching a cluster: `chlab up`](#4-launching-a-cluster-chlab-up)
5. [Managing instances](#5-managing-instances)
6. [Running SQL](#6-running-sql)
7. [Looking inside nodes](#7-looking-inside-nodes)
8. [Object storage (S3)](#8-object-storage-s3)
9. [Iceberg](#9-iceberg)
10. [Spark](#10-spark)
11. [Fault injection between ClickHouse and S3](#11-fault-injection-between-clickhouse-and-s3)
12. [Reproductions](#12-reproductions)
13. [Profiles](#13-profiles)
14. [Web UI](#14-web-ui)
15. [Recipes](#15-recipes)
16. [Reference](#16-reference)

---

## 1. Installing

You need Python 3.12+, Docker and Docker Compose v2.

```bash
git clone https://github.com/Selfeer/chlab.git
cd chlab
pipx install -e .
```

`-e` makes the install editable: `chlab` runs whatever is checked out in that folder, so a
`git pull` is all an update takes. Reinstall (`pipx reinstall chlab`) only when a new Python
dependency is added.

Without pipx:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/chlab --help
```

Optional: `pipx install -e ".[zstd]"` for `.deb` packages compressed with zstd. Without it chlab
uses the `zstd` command when one is installed.

Docker images are pulled or built the first time something needs them: the base image, the
tools image (`chlab py`, `chlab tools`), RustFS, the catalogs, Spark and its Iceberg jars.
Expect the first launch with a new service to take a few minutes.

---

## 2. Core ideas

**Instance.** Every cluster has a name (`lab`, `lake`, `ch-26-3-12-20001`) and its own block of
ports, so several builds run side by side. Commands take the instance name first:
`chlab query lab "..."`.

**Nodes.** ClickHouse nodes are `clickhouse1…N`, filled shard by shard: with 2 shards and
2 replicas, `clickhouse1` and `clickhouse2` are the two replicas of shard 1. Keeper nodes are
`keeper1…N` and run from the same binary.

**Companion services.** `--with` starts extra containers next to the cluster: object storage,
Iceberg catalogs, Spark, a fault-injecting proxy. They are part of the instance and go away
with it.

**Data and lifecycle.** Each node keeps its data in a Docker volume. `stop`/`start` keeps it;
`down` removes containers but keeps the data and the definition; `rm` deletes everything.

**Loopback only.** Every port chlab publishes binds to `127.0.0.1`.

**Where state lives:**

| Path | Contents | Override with |
|---|---|---|
| `~/.local/state/chlab` | instances: definition, generated configs, compose file | `CHLAB_STATE_DIR` |
| `~/.cache/chlab` | downloaded builds, extracted binaries, Spark jars | `CHLAB_CACHE_DIR` |
| `~/.config/chlab` | saved profiles | `CHLAB_CONFIG_DIR` |

The overrides give you a separate, throwaway set of instances:

```bash
CHLAB_STATE_DIR=/tmp/scratch chlab up -c docker://clickhouse/clickhouse-server:25.3 -n tmp
```

---

## 3. Builds: what you can run

`-c` / `--clickhouse` takes any of these:

| You pass | What happens |
|---|---|
| `docker://image:tag` | that image runs unmodified; chlab mounts only its generated configs |
| `https://…/clickhouse-common-static_….deb`, `.tgz` | downloaded once, unpacked, binary mounted into chlab's base image |
| `https://…/clickhouse` | a raw binary, downloaded once, same |
| `./build/programs/clickhouse` | a local binary, used where it is, so it tracks a live build tree |
| `./pkg.deb`, `./pkg.tgz` | a local package, unpacked into the cache |
| `0743a3d` or `commit://0743a3d` | the CI build of that Altinity/ClickHouse commit; see [Builds by commit](#builds-by-commit) |

`url://` is an alias for `https://`, and `file://` for a local path. RPM packages are not
supported.

```bash
chlab up -c docker://altinity/clickhouse-server:26.3.60.20002.altinityantalya -n antalya
chlab up -c https://altinity-build-artifacts.s3.amazonaws.com/PRs/2792/<sha>/<job>/clickhouse-common-static_26.3.17.20001.altinityantalya_amd64.deb -n pr2792
chlab up -c ~/src/ClickHouse/build/programs/clickhouse -n mybuild
chlab up -c 0743a3d                                          # the CI build of a commit
```

### Builds by commit

A commit SHA, full or at least 7 characters, stands in for the package URL. chlab asks GitHub
which PR the commit belongs to, then takes the `clickhouse-common-static` `.deb` that PR's CI
uploaded for it to `altinity-build-artifacts`: from `build_amd_release`, or `build_arm_release`
on an arm64 host. Commits pushed to a branch outside any PR are found too. From there on it is
the same as passing that URL: same download, same cache, version probed only in a container.

```bash
chlab resolve 0743a3d                # shows the package it found, and the version
chlab up -c 0743a3d                  # the fix: instance named 0743a3d
chlab up -c 5d2e6b1                  # the base, side by side: instance named 5d2e6b1
```

- An instance launched from a commit is named after the SHA, not the version: before and after
  a fix are usually the same version.
- The lookup uses GitHub's API without a login, which allows 60 requests an hour. Each commit is
  looked up once and remembered in the cache; `--force-resolve` looks it up again.
- A bare hex string of 7 to 40 characters is read as a commit, not a file. Write `./0743a3d` for
  a file with that name.
- When CI has run on the commit but its build is not uploaded yet, chlab says the build may
  still be running. Try again once the build job finishes.
- CI usually builds only the newest commit of a push, so a commit pushed together with later
  ones has no build of its own. chlab then lists the PR's commits that were built, newest
  first, with their subjects; a later one contains the change too.
- **PRs from forks are not covered.** Their CI keeps builds as GitHub Actions artifacts, which
  need a login to download. chlab reports that the PR is from a fork; download the binary with
  `gh run download` and pass its path.

### Resolving without launching

```bash
chlab resolve docker://clickhouse/clickhouse-server:25.3     # prints what will run, and the version
chlab resolve https://…/clickhouse.deb --json
chlab resolve 0743a3d                                        # also prints the package URL
```

### Versions

chlab asks the binary for its version (`clickhouse server --version`); it does not parse it
from a tag. The version decides SQL syntax chlab generates for you, for example `Iceberg` or
`DataLakeCatalog` engines. To skip detection:

```bash
chlab up -c ./clickhouse --clickhouse-version 26.3.1.1
```

Where the version probe runs:

- **A binary you name on the command line**: on the host first, then in a container if the
  host cannot run it (wrong architecture, missing loader).
- **A downloaded binary, or one named in a reproduction's `repro.yaml`**: only in a container,
  with no network. If that fails, pass `--clickhouse-version`.

### Verifying a build

```bash
chlab up -c https://…/clickhouse.deb --sha256 4f1c…e9
```

`--sha256` is checked against the download, against a build already in the cache, and against
a local file. A cached build not yet checked against that digest is fetched or extracted again.
Plain `http://` sources print a warning; a redirect from `https://` to `http://` is refused.

### The cache

```bash
chlab cache path               # where it is
chlab cache ls                 # everything resolved: version, source, size, instances using it
chlab cache rm 26.3.17         # drop matching builds (version or a piece of the source)
chlab cache rm 92921ad         # a commit build: by the SHA you passed
chlab cache rm --all           # every build chlab downloaded or unpacked; asks first, -y doesn't
chlab cache clear              # every build, plus commit lookups and Spark jars
chlab up -c <url> --force-resolve   # re-download and re-detect for this launch
```

What removal touches, and what it never does:

| Removed | Never touched |
|---|---|
| packages chlab downloaded and binaries it unpacked | a binary or package you passed by path: it is used in place, never copied in |
| leftovers of interrupted downloads | Docker images: they live in Docker (`docker image rm` them) |
| with `clear`: commit lookups and Spark jars | other files in the cache directory, e.g. a shared `CHLAB_CACHE_DIR` |
| | builds an instance runs on, unless `--in-use` |

A build an instance runs on is mounted into its containers, so the instance could not start
again without it. chlab names the instance and keeps the build; `chlab rm` the instance first,
or pass `--in-use` and relaunch it later with `chlab up --recreate`, which downloads the build
again.

---

## 4. Launching a cluster: `chlab up`

### Name

```bash
chlab up -c docker://clickhouse/clickhouse-server:24.8          # named 24-8
chlab up -c docker://altinityinfra/clickhouse-server:1984-26.3.12.20001.altinityantalya
                                                                # named ch-26-3-12-20001
chlab up -c 0743a3dd7a10f49edbcc9afdcd2c5b863cc8a5bd             # named 0743a3dd7a
chlab up -c <build> -n lab                                      # named lab
```

Names are lowercase letters, digits, `-` and `_`, up to 31 characters.

### Topology

```bash
chlab up -c <build> -n lab --shards 2 --replicas 2              # 4 nodes, 1 Keeper (implied)
chlab up -c <build> -n lab --replicas 3 --keeper 3              # a 3-node Keeper ensemble
chlab up -c <build> -n lab --keeper 1                           # Keeper without replication
chlab up -c <build> -n lab --cluster-name prod                  # cluster('prod', ...)
```

| Option | Meaning |
|---|---|
| `-s`, `--shards` | number of shards (default 1) |
| `-r`, `--replicas` | replicas per shard (default 1) |
| `-k`, `--keeper` | Keeper nodes; 1 when replicating, 0 otherwise. Up to 9 |
| `--cluster-name` | name of the generated cluster (default `default_cluster`); letters, digits, `_` |

Up to 30 ClickHouse nodes per instance. Every node gets `{shard}` and `{replica}` macros, so
`ReplicatedMergeTree('/clickhouse/tables/{shard}/t', '{replica}')` works as is.

### Users, roles and grants

```bash
chlab up -c <build> -n rbac \
  -u "reader:pw:readonly" \
  -u "writer:pw" \
  -u "boss:pw:admin" \
  -u "nobody:pw:none" \
  --grant "reader:SELECT ON demo.*" \
  --grant "nobody:SHOW DATABASES ON *.*"
```

`--user` is `name[:password][:role]`. Roles:

| Role | Gets |
|---|---|
| `none` | nothing; build it up with `--grant` |
| `readonly` | `SELECT` and `SHOW` |
| `readwrite` (default) | read, write and DDL |
| `admin` | everything the default user holds, with grant option |

`--grant` is `user:PRIVILEGES ON target` and repeatable. Users are created as SQL objects after
the cluster starts, so they behave like users a real deployment creates, and their passwords
are stored hashed (`sha256_password`).

### Databases

```bash
chlab up -c <build> -n lab -d analytics -d "shared:Replicated" --replicas 2
```

`--database` is `name[:Atomic|Replicated]`. `Replicated` needs Keeper.

### Server settings

```bash
chlab up -c <build> -n tuned \
  --setting max_server_memory_usage=4000000000 \
  --setting max_concurrent_queries=200
```

Each becomes an element in the server's `config.d`.

### Query settings for every session

```bash
chlab up -c <build> -n lab \
  --query-setting allow_insert_into_iceberg=1 \
  --query-setting allow_experimental_database_iceberg=1
```

These go into the default profile, so every query from every client gets them: no `SET` at the
top of each script.

### Demo data

```bash
chlab up -c <build> -n lab --shards 2 --replicas 2 --seed
chlab query lab "SELECT count() FROM demo.events"            # 100000
```

`--seed` creates `demo.events_local` (`MergeTree`, or `ReplicatedMergeTree` when replicated) on
every node, and `demo.events`, a `Distributed` table over the cluster. The 100,000 rows are
split across shards so the distributed table sees each row once. Columns: `event_time`,
`user_id`, `event_type`, `country`, `value`.

### Companion services

```bash
chlab up -c <build> -n lake --with s3 --with iceberg-rest --with spark --with toxiproxy
```

| Service | What it is | Needs |
|---|---|---|
| `s3` | RustFS object storage | — |
| `iceberg-rest` | Apache's Iceberg REST catalog (`apache/iceberg-rest-fixture:1.9.1`) | `s3` |
| `ice-rest` | Altinity's Iceberg REST catalog (`altinity/ice-rest-catalog:0.16.0`) | `s3` |
| `spark` | Spark 3.5.5 with Iceberg 1.9.1 | `s3` and a catalog |
| `toxiproxy` | fault-injecting proxy in front of `s3` | `s3` |

`--bucket` and `--s3-user` configure the `s3` service: see [Object storage](#8-object-storage-s3).

### Relaunching in place

```bash
chlab up -c <newer build> -n lab --recreate
```

Same name, same ports, same data volumes, new build or options. Without `--recreate`,
`chlab up` refuses an existing name.

### All options

| Option | Meaning |
|---|---|
| `-c`, `--clickhouse` | **required**; the build |
| `-n`, `--name` | instance name |
| `-s`, `--shards`, `-r`, `--replicas`, `-k`, `--keeper` | topology |
| `-u`, `--user`, `--grant` | users |
| `-d`, `--database` | databases |
| `--setting` | server setting `key=value` |
| `--query-setting` | default-profile setting `key=value` |
| `-w`, `--with` | companion service |
| `--bucket`, `--s3-user` | S3 buckets and identities |
| `--seed` / `--no-seed` | demo data (`--no-seed` overrides a profile) |
| `--cluster-name` | cluster name |
| `-p`, `--profile` | start from a saved profile |
| `--clickhouse-version` | skip version detection |
| `--force-resolve` | re-download, ignoring the cache |
| `--sha256` | verify the build |
| `--recreate` | relaunch an existing instance in place |

---

## 5. Managing instances

```bash
chlab ls                       # every instance: state, version, nodes, ports
chlab ls --json
chlab status lab               # one instance: nodes, keepers, services, endpoints
chlab status lab --json

chlab stop lab                 # stop containers, keep everything
chlab start lab                # start again, wait until healthy
chlab restart lab              # restart everything and wait until ready
chlab restart lab --node clickhouse2 --node keeper1   # just these

chlab down lab                 # remove containers; keep data and definition (start brings it back)
chlab rm lab                   # delete containers, volumes and the definition (asks first)
chlab rm lab -y

chlab logs lab                 # the last 200 lines of every service
chlab logs lab clickhouse2 --tail 1000
chlab logs lab keeper1 -f      # follow
```

`restart` is the quickest way to check that something survives a server reopening it: a
setting, a table's metadata, a cache.

If Docker cannot remove an instance, `rm` keeps its definition so you can try again, and tells
you which directory to delete to forget it anyway.

---

## 6. Running SQL

### One statement

```bash
chlab query lab "SELECT version()"                        # first node
chlab query lab "SELECT hostName()" --node clickhouse3
chlab query lab "SELECT 1" -u dev --password pw            # as another user
chlab query lab "SELECT * FROM t" -d analytics             # default database
chlab query lab "SELECT sum(number) FROM numbers(1000000000)" -s max_threads=1 -s max_block_size=1000
chlab query lab "SELECT 1" --json
```

### Every node at once

```bash
chlab query lab --all "SELECT count() FROM demo.events_local"
```

Runs on every node and reports whether the results agree: the quickest check for replication
or for one node behaving differently.

### A file of statements

```bash
chlab query lab -f setup.sql
chlab query lab -f - <<'SQL'
CREATE TABLE t (a Int32) ENGINE = MergeTree ORDER BY a;
INSERT INTO t VALUES (1), (2);
SELECT * FROM t;
SQL
chlab query lab -f checks.sql --all --format TSV
```

`--file` runs `clickhouse-client --multiquery` inside the node, prints the client's own output,
stops at the first error and exits with the client's code.

### Errors

A failing query exits 1. With `--json` the failure is part of the output, with ClickHouse's
error code:

```bash
chlab query lab "SELECT * FROM nope" --json
# [{"node": "clickhouse1", "error": "Code: 60. DB::Exception: Unknown table ...", "code": 60}]
```

### ProfileEvents

`--events REGEX` reports the query's `ProfileEvents` whose names match, summed over every node
that took part, including the pieces `s3Cluster` or a `Distributed` table sent to other nodes:

```bash
chlab query lake "SELECT count() FROM s3Cluster(default_cluster, s3, filename = 'data/*.parquet')" \
  -e 'S3GetObject$|ReadBufferFromS3Bytes'
chlab query lab "SELECT * FROM demo.events WHERE user_id = 7" -e 'SelectedMarks|SelectedRows'
chlab query lab "SELECT 1" -e .                              # every event
```

This is how a review's claim like "N separate GETs per file" becomes a number.

### Interactive client

```bash
chlab client lab                # clickhouse-client on the first node
chlab client lab clickhouse2
```

---

## 7. Looking inside nodes

### Run a command in a node

```bash
chlab exec lab -- ls /var/lib/clickhouse/user_files
chlab exec lab --node clickhouse2 -- cat /etc/clickhouse-server/config.d/10-chlab-cluster.xml
chlab exec lab --node keeper1 -- cat /etc/clickhouse-keeper/keeper_config.xml
chlab exec lab                                  # a shell
chlab exec lab -- sh -c 'du -sh /var/lib/clickhouse/store/*' < /dev/null
```

It exits with the command's own code, passes stdin through, and allocates a terminal only when
there is one, so it behaves the same in scripts and by hand.

### Copy files

```bash
chlab cp ./data.parquet lab:/var/lib/clickhouse/user_files/        # into the first node
chlab cp ./crafted/ lab/clickhouse2:/var/lib/clickhouse/user_files/ # a directory, a given node
chlab cp lab:/var/lib/clickhouse/user_files/t/metadata ./metadata   # out of a node
```

One side is `NAME[/NODE]:PATH`, the other a local path.

### Endpoints and credentials

```bash
chlab env lab
chlab env lab --json
```

For every node and service: host ports, container names, addresses inside the Docker network,
credentials, and ready-to-run snippets such as the `CREATE DATABASE` for each Iceberg catalog
in the syntax this version needs. It is meant for scripts and agents: everything needed to
talk to the instance, in one place.

---

## 8. Object storage (S3)

`--with s3` starts [RustFS](https://github.com/rustfs/rustfs), the S3 server
clickhouse-regression uses, and wires every node to it.

```bash
chlab up -c <build> -n lake --with s3
chlab query lake "INSERT INTO FUNCTION s3(s3, filename = 'data/t.parquet') SELECT number AS x FROM numbers(1000)"
chlab query lake "SELECT count() FROM s3(s3, filename = 'data/*.parquet')"
```

### What you get

- The server is `http://s3:9000` inside the network; `chlab env lake` shows the host port.
- Root credentials `admin` / `password`, region `us-east-1`, path-style addressing.
- A bucket named `warehouse`, unless you pass `--bucket`.
- Named collections on every node: `s3` for the first bucket and `s3_<bucket>` for each one, so
  queries need no URLs or keys: `s3(s3_other, filename = 'x.csv')`.

### Buckets

```bash
chlab up -c <build> -n lake --with s3 --bucket warehouse --bucket archive
chlab s3 mb lake scratch                       # after launch
```

Names are 3–63 lowercase letters, digits, `.` or `-`. The first bucket is the default one.

### Scoped S3 users

```bash
chlab up -c <build> -n lake --with s3 --bucket warehouse --bucket archive \
  --s3-user reader:readerpass:readonly:warehouse \
  --s3-user loader:loaderpass:writeonly:archive \
  --s3-user full:fullpass1
```

`--s3-user` is `name:secret[:readwrite|readonly|writeonly[:bucket,bucket…]]`. Secrets need 8
or more characters. With no bucket list the user gets every bucket. Use these to test what
ClickHouse does when storage refuses a request:

```bash
chlab s3 ls lake archive --as reader           # refused
```

### ClickHouse users and S3

chlab's roles grant nothing on S3. Grant it explicitly:

```bash
chlab up -c <build> -n lake --with s3 -u dev:pw \
  --grant "dev:NAMED COLLECTION ON s3" \
  --grant "dev:READ, WRITE ON S3"
```

Older releases spell the second one `S3 ON *.*`.

### Working with files: `chlab s3`

`chlab s3` runs `mc` in a throwaway container on the instance's network, so nothing is
installed on the host. Paths are `BUCKET/KEY`.

```bash
chlab s3 ls  lake                                   # buckets
chlab s3 ls  lake warehouse/data -r                 # objects, recursively
chlab s3 ls  lake warehouse --json
chlab s3 put lake ./a.parquet ./tables/ warehouse/in/   # files and directories; / means "into"
chlab s3 get lake warehouse/in/a.parquet ./a.parquet
chlab s3 get lake warehouse/in/ ./out                # a whole prefix into an existing directory
chlab s3 cat lake warehouse/t/metadata/00001-….metadata.json
chlab s3 rm  lake warehouse/in/a.parquet
chlab s3 rm  lake warehouse/in -r                    # everything under a prefix
chlab s3 mb  lake scratch
chlab s3 mc  lake -- stat s3/warehouse/in/a.parquet  # any mc command; the alias is s3
chlab s3 mc  lake -- pipe s3/warehouse/raw.csv < raw.csv
```

Every subcommand takes `--as USER` to act as an `--s3-user` identity instead of root.

---

## 9. Iceberg

### Four ways ClickHouse meets Iceberg

| Setup | Launch with | ClickHouse side |
|---|---|---|
| no catalog, on S3 | `--with s3` | `icebergS3(s3, filename = 'path/to/table')`, `ENGINE = IcebergS3(...)` |
| no catalog, local disk | nothing extra | `ENGINE = IcebergLocal('/var/lib/clickhouse/user_files/t/', 'Parquet')` |
| Apache REST catalog | `--with s3 --with iceberg-rest` | `DataLakeCatalog` database |
| Altinity ice-rest-catalog | `--with s3 --with ice-rest` | `DataLakeCatalog` database, bearer token |

You can run both catalogs in one instance.

### Without a catalog

```bash
chlab up -c <build> -n ice --query-setting allow_insert_into_iceberg=1
chlab query ice -f - <<'SQL'
CREATE TABLE t (a Int32) ENGINE = IcebergLocal('/var/lib/clickhouse/user_files/t/', 'Parquet');
INSERT INTO t VALUES (1), (2);
SELECT * FROM t;
SQL
chlab exec ice -- ls /var/lib/clickhouse/user_files/t/metadata
```

### With a catalog

```bash
chlab up -c <build> -n lake --with s3 --with iceberg-rest
chlab env lake                 # prints the CREATE DATABASE for the catalog
```

The statement `chlab env` prints looks like this, using `Iceberg` instead of `DataLakeCatalog`
before 25.3:

```sql
SET allow_experimental_database_iceberg = 1;
CREATE DATABASE iceberg_rest ENGINE = DataLakeCatalog('http://iceberg-rest:8181/v1', 'admin', 'password')
SETTINGS catalog_type = 'rest', storage_endpoint = 'http://s3:9000/warehouse', warehouse = 's3://warehouse/'
```

The catalogs keep their state on a volume, so tables survive `stop`/`start`.

| | `iceberg-rest` | `ice-rest` |
|---|---|---|
| Image | `apache/iceberg-rest-fixture:1.9.1` | `altinity/ice-rest-catalog:0.16.0` |
| Inside the network | `http://iceberg-rest:8181` | `http://ice-rest:5000` |
| Auth | none | bearer token `foo` |
| pyiceberg / Spark name | `rest` | `ice` |

### Writing tables with Python: `chlab py`

`chlab py` runs a script in the tools container: Python 3.12 with pyiceberg 0.9.0,
pyarrow 20.0.0 and boto3 1.34.146, on the instance's network, with catalogs, S3 and the
ClickHouse nodes configured through the environment. The current directory is mounted as the
working directory, so the script can read local files and leave results there.

```python
# make_table.py
import pyarrow as pa
from chlab_tools import BUCKET, catalog, rows

cat = catalog()                       # the first catalog; catalog("ice") for ice-rest
cat.create_namespace_if_not_exists("demo")
table = cat.create_table(
    "demo.events",
    schema=pa.schema([("id", pa.int64()), ("name", pa.string())]),
    location=f"s3://{BUCKET}/events",
)
table.append(pa.table({"id": [1, 2, 3], "name": ["a", "b", "c"]}))
print(rows("SELECT count() AS c FROM icebergS3(s3, filename = 'events')"))
```

```bash
chlab py lake make_table.py
chlab py lake make_table.py --rows 1000        # arguments after the script go to it
chlab py lake - <<'EOF'
from chlab_tools import query
print(query("SELECT version()"))
EOF
```

`chlab_tools` gives you:

| Name | What it is |
|---|---|
| `catalog(name=None)` | a pyiceberg catalog; the first one by default |
| `s3()` | a boto3 S3 client, path-style, as root |
| `query(sql, node=None, user="default", password="", settings=None)` | one statement over HTTP; returns the raw body |
| `rows(sql, **kwargs)` | a query's rows as a list of dicts |
| `QueryError` | raised by `query`; `.code` is ClickHouse's error code |
| `BUCKET`, `BUCKETS` | the default bucket, and all of them |
| `CATALOGS` | catalog names available, e.g. `["rest", "ice"]` |
| `NODES` | node name → HTTP URL inside the network |

The environment is the standard one, so plain `load_catalog("rest")` and `boto3.client("s3")`
work too (`PYICEBERG_CATALOG__*`, `AWS_*`).

### Any other tool: `chlab tools`

Same container and environment, any command: `jq`, `mc`, `curl`, `python`.

```bash
chlab tools lake -- mc ls -r s3/warehouse/events/metadata
chlab tools lake -- sh -c 'mc cat s3/warehouse/events/metadata/<file>.metadata.json | jq ".\"metadata-log\""'
chlab tools lake -- curl -s http://iceberg-rest:8181/v1/namespaces
chlab tools lake                                # an interactive shell
```

---

## 10. Spark

For tables pyiceberg cannot write: format v3, deletion vectors, merge-on-read deletes and
updates, `MERGE INTO`, and maintenance procedures such as `rewrite_data_files`.

```bash
chlab up -c <build> -n lake --with s3 --with iceberg-rest --with spark
chlab spark lake "
  CREATE NAMESPACE IF NOT EXISTS demo;
  CREATE TABLE demo.t (id BIGINT, s STRING) USING iceberg
    TBLPROPERTIES ('format-version' = '3',
                   'write.delete.mode' = 'merge-on-read',
                   'write.update.mode' = 'merge-on-read',
                   'write.merge.mode' = 'merge-on-read');
  INSERT INTO demo.t SELECT id, CAST(id AS STRING) FROM range(1000);
  DELETE FROM demo.t WHERE id % 10 = 0;"
chlab query lake "SELECT count() FROM icebergS3(s3, filename = 'demo/t')"      # 900
```

```bash
chlab spark lake -f statements.sql
chlab spark lake -f - < statements.sql
chlab spark lake "CALL rest.system.rewrite_data_files('demo.t')"
chlab spark lake "SELECT * FROM ice.demo.t"       # name the catalog when you run both
```

- Catalogs have the pyiceberg names (`rest`, `ice`), and the first is the default, so a table
  written by Spark is read by pyiceberg and ClickHouse, and the other way round.
- It is clickhouse-regression's image (`tabulario/spark-iceberg`, Spark 3.5.5, pinned by
  digest) with the Iceberg 1.9.1 runtime in place of its 1.8.1 jars, as the regression suite
  does: 1.8.1 writes v3 tables the 1.9.1 catalog rejects. The jars come from Maven Central once
  and are checked against pinned SHA-256 sums.
- Every call starts a JVM (10–40 seconds), so put several statements in one call.
- `chlab env lake` prints ready-made SQL for a v3 table, a delete and a compaction.

---

## 11. Fault injection between ClickHouse and S3

`--with toxiproxy` puts [Toxiproxy](https://github.com/Shopify/toxiproxy) in front of the S3
service. Reads through the `s3_proxy` named collections (`s3_proxy_<bucket>` for each bucket)
go through it; `s3` stays direct, so the same files can be read both ways and compared.

```bash
chlab up -c <build> -n slow --with s3 --with toxiproxy
chlab query slow "INSERT INTO FUNCTION s3(s3, filename = 'data/t.parquet') SELECT number AS x FROM numbers(1000000)"

chlab proxy latency slow 200                 # +200 ms on every response
chlab query slow "SELECT count() FROM s3(s3_proxy, filename = 'data/*.parquet')" -e 'S3GetObject$'
chlab query slow "SELECT count() FROM s3(s3,       filename = 'data/*.parquet')" -e 'S3GetObject$'
```

| Command | Effect |
|---|---|
| `chlab proxy latency NAME MS [--jitter MS] [--upstream]` | delay every response (or request, with `--upstream`) |
| `chlab proxy bandwidth NAME KBPS [--upstream]` | limit throughput, in KB/s |
| `chlab proxy timeout NAME MS [--upstream]` | stop all data, then close the connection after MS; `0` holds it forever |
| `chlab proxy down NAME` | refuse every connection: storage is gone |
| `chlab proxy up NAME` | accept connections again, keeping faults |
| `chlab proxy reset NAME` | remove every fault and bring the proxy up |
| `chlab proxy status NAME [--json]` | what is active |

A new fault of the same kind and direction replaces the old one; different kinds stack.

Latency turns request counts into time: "separate GETs dominate cold reads" becomes seconds you
can measure, not only a ProfileEvents number. `down` and `timeout` show how a build handles
storage failing: which error, how fast, and whether `max_execution_time` holds.

---

## 12. Reproductions

A reproduction is a directory: `repro.yaml` describes the cluster, and numbered files are the
steps. `chlab repro run` launches a fresh instance, runs the steps in name order, checks each
against its expectation, removes the instance and writes a report. It is built so that anyone
(a person or an agent) handed a review finding can turn it into a runnable check, and so the
same directory becomes the regression test for the fix.

### Layout

```
repro/2792-metadata-log/
  repro.yaml                  title, builds, and the cluster
  01-create.sql               SQL on the first node
  02-optimize.sql
  03-metadata-log.sh          shell, here inside node clickhouse1
  03-metadata-log.reference   the output 03 must produce
  04-restart.chlab            chlab commands
  05-count.sql
  05-count.reference
  data.parquet                any file the steps use
```

### Commands

```bash
chlab repro init repro/my-finding --title "What is wrong" --with s3 --with iceberg-rest
chlab repro check repro/my-finding                         # validate, launch nothing
chlab repro run repro/my-finding -c <build>
chlab repro run repro/my-finding -c <pr build> --compare <base build>
chlab repro run repro/my-finding --keep                    # leave instances up to inspect
chlab repro run repro/my-finding --out /tmp/result --json
```

| Option of `repro run` | Meaning |
|---|---|
| `-c`, `--clickhouse` | build to run on; defaults to `clickhouse:` in `repro.yaml` |
| `--compare` | also run on this build and report where the two differ |
| `--no-compare` | ignore `compare:` in `repro.yaml` |
| `--keep` | leave the instances running (named `repro-<dir>-1`, `-2`) |
| `--out` | where to write results; default `<dir>/results/<timestamp>` |
| `--json` | print `result.json` to stdout |

### `repro.yaml`

```yaml
title: Iceberg metadata-log records the previous metadata file
clickhouse: docker://altinity/clickhouse-server:26.3.60.20002.altinityantalya
compare: docker://altinity/clickhouse-server:25.8.16.10001.altinityantalya

shards: 1
replicas: 2
keeper: 1
cluster_name: default_cluster
users: ["dev:pw:readwrite", "reader:pw:readonly"]
grants: ["reader:SELECT ON default.*"]
databases: ["analytics", "shared:Replicated"]
settings:                      # server settings
  max_concurrent_queries: 200
query_settings:                # default profile
  allow_insert_into_iceberg: 1
with: [s3, iceberg-rest]
buckets: [warehouse, archive]
s3_users: ["reader:readerpass:readonly:warehouse"]
seed: false
```

Every key is optional, and the values are exactly those of `chlab up`. An unknown key is an
error, so a typo cannot launch the wrong cluster. `-c` on the command line replaces
`clickhouse:`, and `--no-compare` drops `compare:`.

`clickhouse:` and `compare:` take commit SHAs too. Quote them: YAML reads `1234567` as a number
and `0123456` as an octal one, so chlab rejects an unquoted value rather than guess.

```yaml
clickhouse: "0743a3d"          # the fix
compare: "5d2e6b1"             # its base
```

### Step types

| File | Runs |
|---|---|
| `.sql` | `clickhouse-client --multiquery` on the first node (or the `node` directive); TSV output |
| `.sh` | `sh -e` in the tools container, or inside a node with `# chlab: node clickhouse1` |
| `.py` | Python in the tools container, with pyiceberg and `chlab_tools` |
| `.chlab` | one chlab command per line, without the instance name |
| `.spark` | Spark SQL; needs `spark` in `with:` |

Steps run in file-name order, with the reproduction directory as the working directory, so
files next to them are at hand.

### `.chlab` steps

```
# 04-faults.chlab
proxy latency 500
s3 put ./crafted.parquet warehouse/in/
restart --node clickhouse2
cp ./users.xml {instance}:/etc/clickhouse-server/users.d/
query "SYSTEM DROP FILESYSTEM CACHE"
```

The instance name is inserted after the command (after the subcommand for `s3` and `proxy`).
Where it belongs elsewhere, as in `cp`, write `{instance}`. Allowed commands: `restart`,
`stop`, `start`, `exec`, `cp`, `s3`, `query`, `py`, `tools`, `logs`, `proxy`, `spark`. The
runner owns the instance's life, so `up`, `down` and `rm` are not allowed.

### Expectations

**Write expectations for the correct behaviour**, as a regression test would. A reproduced bug
then shows up as a failed step, and once the fix lands the same directory passes.

| Expectation | Meaning |
|---|---|
| `NN-step.reference` file | the output must equal it (trailing whitespace ignored) |
| `-- chlab: expect ok` | the step succeeds (the default) |
| `-- chlab: expect error 497` | the step fails with this ClickHouse error code; the code is optional |
| `-- chlab: expect contains TEXT` | the output contains TEXT; repeatable |
| `-- chlab: expect empty` | no output |

Other directives:

| Directive | For | Meaning |
|---|---|---|
| `node clickhouse2` | `.sql`, `.sh` | where the step runs |
| `user dev:pw` | `.sql` | run as this user |
| `setting key=value` | `.sql` | query setting; repeatable |
| `timeout 300` | all | seconds before the step is stopped (default 600) |

Directives start with `--` in `.sql` and `.spark` files and with `#` in `.sh`, `.py` and
`.chlab` files.

```sql
-- 03-denied.sql
-- chlab: user reader:pw
-- chlab: expect error 497
INSERT INTO t VALUES (3);
```

```sql
-- 04-pruning.sql
-- chlab: setting use_iceberg_partition_pruning=1
-- chlab: expect contains 1
SELECT count() > 0 FROM t WHERE p = 'a';
```

### Results

`repro run` writes `result.json` (every step's exit code, ClickHouse error code, output,
failures and diff) and `report.md`, short enough to paste under a PR. It prints a line per step
as it goes.

| Exit code | Meaning |
|---|---|
| `0` | every step met its expectation on every build |
| `1` | a step did not: usually, the bug reproduced |
| `2` | a cluster could not be launched |

With `--compare`, the report also lists every step where the two builds behaved differently:
the quickest way to tell "the PR fixed it" from "both builds behave the same".

### What a reproduction can touch

A reproduction is often written from a PR's own text, so it is kept away from the rest of the
host. SQL, `.sh`, `.py` and `.spark` steps run inside the instance's containers, which see only
the reproduction directory. `.chlab` steps run chlab on the host but may name only their own
instance, and may read or write only files inside the reproduction directory. A build named in
`repro.yaml` is never executed on the host. The containers do have network access.

### A complete example

The repository ships `examples/repro/2792-metadata-log`:

```bash
chlab repro run examples/repro/2792-metadata-log
chlab repro run examples/repro/2792-metadata-log -c <pr build> --compare docker://altinity/clickhouse-server:26.3.60.20002.altinityantalya
chlab repro run examples/repro/2792-metadata-log -c <fix sha> --compare <base sha>
```

```sql
-- 01-create.sql: two inserts into a local Iceberg table
SET allow_insert_into_iceberg = 1;
CREATE TABLE t (a Int32) ENGINE = IcebergLocal('/var/lib/clickhouse/user_files/t/', 'Parquet');
INSERT INTO t VALUES (1);
INSERT INTO t VALUES (2);
```

```sql
-- 02-optimize.sql
OPTIMIZE TABLE t SETTINGS allow_experimental_iceberg_compaction = 1;
```

```sh
# 03-metadata-log.sh
# chlab: node clickhouse1
cd /var/lib/clickhouse/user_files/t/metadata
latest=$(ls | grep -E '^v[0-9]+.*\.metadata\.json$' | sort -V | tail -1)
last=$(tr -d '\n ' < "$latest" | grep -o '"metadata-log":\[[^]]*\]' \
  | grep -o '"metadata-file":"[^"]*' | tail -1 | sed 's#.*/##')
if [ "$last" = "$latest" ]; then echo "$latest lists itself in metadata-log"
else echo "metadata-log ends with the previous file"; fi
```

`03-metadata-log.reference` holds `metadata-log ends with the previous file`;
`04-restart.chlab` is the single line `restart`; `05-count.sql` is `SELECT count() FROM t;`
with the reference `2`.

---

## 13. Profiles

A profile is a saved cluster setup (topology, users, databases, settings, services) to launch
against any build.

```bash
chlab up -c <build> -n repl --shards 2 --replicas 2 -u dev:pw --seed --with s3
chlab profiles save 2x2-s3 repl
chlab profiles ls
chlab up -c <another build> -n other --profile 2x2-s3
chlab up -c <another build> --profile 2x2-s3 --no-seed --replicas 3   # explicit options win
chlab profiles rm 2x2-s3
```

Profiles are kept in `~/.config/chlab/profiles.json`, with mode `0600` because they include
user passwords.

---

## 14. Web UI

```bash
chlab ui                         # http://127.0.0.1:7777, opens a browser
chlab ui --port 8080 --no-open
```

- A form to create a cluster: build, topology, users, databases, settings, services, seed
  data, and saving it as a profile.
- A dashboard of instances, with start, stop and delete, and links to each node's `/play`.
- A SQL editor that runs on one node or on all of them and compares the results.

The UI serves only on loopback, because its API has no authentication. To use it from another
machine, forward the port: `ssh -L 7777:127.0.0.1:7777 <host>`.

---

## 15. Recipes

### Compare two versions on the same query

```bash
chlab up -c docker://clickhouse/clickhouse-server:24.8 -n v24 --seed
chlab up -c docker://clickhouse/clickhouse-server:25.3 -n v25 --seed
for v in v24 v25; do chlab query $v "SELECT quantileTDigest(0.9)(value) FROM demo.events"; done
```

### A PR build against its base

```bash
chlab up -c https://…/PRs/2588/<sha>/…/clickhouse-common-static_…_amd64.deb -n pr --with s3
chlab up -c docker://altinity/clickhouse-server:<base tag> -n base --with s3
```

Or by commit, without looking up either package:

```bash
chlab up -c <fix sha> --with s3
chlab up -c <base sha> --with s3
```

Or as a reproduction, which does both in one command and lists the differences:
`chlab repro run repro/2588 -c <fix sha> --compare <base sha>`. Any build works in either
place: a commit, a URL, an image.

### Check replication

```bash
chlab up -c <build> -n repl --shards 2 --replicas 2 --seed
chlab query repl --all "SELECT getMacro('shard'), count() FROM demo.events_local"
chlab query repl "SELECT database, table, total_replicas, active_replicas FROM system.replicas"
chlab stop repl && chlab start repl
chlab restart repl --node clickhouse2
chlab query repl --all "SELECT count() FROM demo.events_local"
```

### Test access control

```bash
chlab up -c <build> -n rbac -u "reader:pw:readonly" -u "boss:pw:admin" \
  --grant "reader:SELECT ON demo.*" --seed
chlab query rbac "CREATE DATABASE nope" -u reader --password pw --json   # code 497
chlab query rbac "CREATE DATABASE yep"  -u boss   --password pw
```

### Count S3 requests a query makes

```bash
chlab up -c <build> -n lake --with s3 --shards 2
chlab query lake "INSERT INTO FUNCTION s3(s3, filename = 'data/{_partition_id}.parquet') PARTITION BY x % 4 SELECT number AS x FROM numbers(1000000)"
chlab query lake "SELECT count() FROM s3Cluster(default_cluster, s3, filename = 'data/*.parquet')" \
  -e 'S3GetObject$|S3HeadObject$|ReadBufferFromS3Bytes'
```

### Storage that refuses: a read-only S3 identity

```bash
chlab up -c <build> -n deny --with s3 --s3-user ro:readonly1:readonly
chlab query deny "INSERT INTO FUNCTION s3('http://s3:9000/warehouse/x.csv', 'ro', 'readonly1', 'CSV') SELECT 1" --json
chlab s3 ls deny warehouse --as ro                       # reading is allowed
```

### Iceberg written by Spark, read by ClickHouse through the catalog

```bash
chlab up -c <build> -n v3 --with s3 --with iceberg-rest --with spark
chlab spark v3 "CREATE NAMESPACE demo; CREATE TABLE demo.t (id BIGINT) USING iceberg TBLPROPERTIES ('format-version'='3', 'write.delete.mode'='merge-on-read'); INSERT INTO demo.t SELECT id FROM range(100); DELETE FROM demo.t WHERE id < 10"
chlab env v3                                   # copy the CREATE DATABASE line
chlab query v3 -f - <<'SQL'
SET allow_experimental_database_iceberg = 1;
CREATE DATABASE cat ENGINE = DataLakeCatalog('http://iceberg-rest:8181/v1', 'admin', 'password')
SETTINGS catalog_type = 'rest', storage_endpoint = 'http://s3:9000/warehouse', warehouse = 's3://warehouse/';
SELECT count() FROM cat.`demo.t`;
SQL
```

### Slow storage

```bash
chlab up -c <build> -n slow --with s3 --with toxiproxy
chlab proxy latency slow 300 --jitter 100
chlab query slow "SELECT count() FROM s3(s3_proxy, filename = 'data/*.parquet') SETTINGS max_execution_time = 5" --json
chlab proxy down slow
chlab query slow "SELECT count() FROM s3(s3_proxy, filename = 'data/*.parquet')" --json
chlab proxy reset slow
```

### Your own build tree

```bash
chlab up -c ~/src/ClickHouse/build/programs/clickhouse -n dev --seed
# rebuild ...
chlab up -c ~/src/ClickHouse/build/programs/clickhouse -n dev --recreate   # same ports and data
```

---

## 16. Reference

### Commands

| Command | Purpose |
|---|---|
| `up` | launch a cluster |
| `ls`, `status` | list instances, describe one |
| `stop`, `start`, `restart`, `down`, `rm` | lifecycle |
| `logs` | container logs |
| `query`, `client` | SQL |
| `exec`, `cp` | commands and files inside nodes |
| `env` | endpoints, credentials, snippets |
| `s3 ls/put/get/cat/rm/mb/mc` | object storage |
| `py`, `tools` | the tools container |
| `spark` | Spark SQL |
| `proxy latency/bandwidth/timeout/down/up/reset/status` | faults between ClickHouse and S3 |
| `repro init/check/run` | reproductions |
| `profiles ls/save/rm` | saved setups |
| `resolve`, `cache path/ls/rm/clear` | builds and the cache |
| `ui` | web interface |

### Ports

Each instance gets one block of host ports, all on `127.0.0.1`, stable for its life:

| Offset from the block start | Port |
|---|---|
| `+0`, `+10`, `+20`, … | HTTP of `clickhouse1`, `clickhouse2`, … |
| `+1`, `+11`, `+21`, … | native TCP of the same nodes |
| `+300`, `+310`, … | Keeper client ports |
| `+390`, `+400`, … | companion services, in `--with` order |

`chlab status` and `chlab env` show the actual numbers.

### Inside the Docker network

| Host name | Port | What |
|---|---|---|
| `clickhouse1…N` | 8123 HTTP, 9000 native | ClickHouse nodes |
| `keeper1…N` | 9181 | Keeper |
| `s3` | 9000 | RustFS (`admin` / `password`) |
| `iceberg-rest` | 8181 | Apache REST catalog |
| `ice-rest` | 5000 | Altinity ice-rest-catalog (token `foo`) |
| `toxiproxy` | 8474 API, 9100 proxy to `s3:9000` | fault proxy |
| `spark` | — | runs `spark-sql` on demand |

### Named collections on every node (with `--with s3`)

| Name | Points at |
|---|---|
| `s3` | the first bucket, directly |
| `s3_<bucket>` | that bucket, directly |
| `s3_proxy` | the first bucket, through toxiproxy (with `--with toxiproxy`) |
| `s3_proxy_<bucket>` | that bucket, through toxiproxy |

### Limits

| | |
|---|---|
| ClickHouse nodes per instance | 30 |
| Keeper nodes | 9 |
| Instance name | lowercase letters, digits, `-`, `_`; up to 31 characters |
| S3 user secret | 8 characters or more |
| Packages | `.deb`, `.tgz`, raw binaries, Docker images, Altinity/ClickHouse commit SHAs; not RPM |
| Commit lookups | 60 an hour (GitHub's anonymous limit); each commit only once, then cached. Fork PRs not covered |
