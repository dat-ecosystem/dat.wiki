Dat recipes:

install dat + ldjson-csv (for converting csvs into line delimited json)

```sh
npm install dat ldjson-csv
```

make a new empty dat store:

```sh
mkdir my-dat-store
cd my-dat-store
dat init
```

import airline on-time performance flight data for a given year into a dat store:

```sh
curl http://stat-computing.org/dataexpo/2009/1988.csv.bz2 | bzip2 -d | ldjson-csv | dat
```

import local csv file into a dat store:

```
cat csv | ldjson-csv | dat
```
