You want to make a simple graph, you know which Time series you want on it, but the result is not as expected. 
Let's enhance this ones.

Every time you see `READ_TOKEN`, replace it by a valid Warp10 read token.

## Basic Warp10 query

Let's take the minimal query:

```
[ 'READ_TOKEN' 'os.cpu' {} NOW 1 h ] FETCH
```

This query will display a metric named **os.cpu** ont the graph. The first issue you will notice appear when you try to change the time range on you dashboard settings (Grafana top right corner)

We might make this query dynamic, isn't it ?

```
[ 'READ_TOKEN' 'os.cpu' {} $end $interval ] FETCH
```

Wait ! what is `$end` `$interval`? This is 2 variables injected on top of your query, there are respectively the right limit of the graph (equivalent to now) and the time interval chosen (Ex: 1 h)

Query with this variables will adapt your time query to match Grafana ones.

There is some others variables injected, see [Variables section](https://github.com/ovh/grafana-warp10/wiki/Query-variables)







