You need to SSH into the production server.

First use the `df` command to check if the disk is full.

It should look like this:

```
Filesystem     1K-blocks     Used Available Use% Mounted on
/dev/root       78459080 46102068  28356060  62% /
...
```

If Use% for `/` is very high, like nearly 100%, then it's possible Elasticsearch is pitching a fit due to a lack of disk space to work with. Freeing up disk space is outside the scope of this page, it usually comes down to using `ncdu` to try and figure out what has munched all the disk space, and then how to safely free that space.


Next, try running the following:

```
docker restart sc-elasticsearch
```

This might be enough to cause the search to start working again. If not, try re-indexing:

```
cd /opt/suttacentral
make index-elasticsearch
```

Sometimes the index-elasticsearch script will fail partway through, in which case run it again (it will resume where it left off), until it completes.

When testing if the search works, make sure to perform new queries since the browser is allowed to cache search results (for 24 hours), and will cheerfully cache a query with 0 results.

If after performing these steps search is still not functioning you may proceed to panic.