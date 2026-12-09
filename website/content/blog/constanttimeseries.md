---
title: "Constant Time Series"
date: 2026-12-09T14:15:14+01:00
draft: false
---

I've written recently about my project to [correlate all the time series](/2026/11/correlating-time-series-at-scale/) and
noted the large number of constant time series. 

I became interested in why so many time series are constant. Is it just because much of my cluster is idle, or are other things
at play? Can I use this observation to scale my correlation computations more efficiently?

I noticed the constant time series because they were creating trouble with the correlation join implementation:
near-constant or constant time series give rise to collinear vectors in the matrix that we run SVD on.
They also end up all in one big bucket during pairwise comparison. And all this work is for nothing because constant
time series are trivially correlated.

So I drop them from processing early on: if a time series has near-constant values during the current time window, it doesn't get processed.

This reduces the number of time series I have to process quite drastically. However, a constant time series might become non-constant 
later, and then I'll have to process it. In fact, a normally constant time series becoming non-constant might be an interesting signal
that something is happening, and correlation information would be especially interesting in that situation. I'll come back to this later.

First, why are there so many constant time series? In my test cluster, sometimes 50% or more of my total time series are constant.
I haven't made statistics, but I have tried to sort them into categories.

There is one obvious reason for time series being constant, and that is not having any traffic. I run load tests or other simulated traffic in my test cluster to counter that, so the categories below are for time series that are constant even with traffic.

### Constant by design

A lot of `*_info` metrics have a constant value of 1 because the actual value is in the labels. 
These should be fine to exclude from correlation analysis by default, so we can drop them before they even get to the system
(e.g. via exclusion at the remote write protocol level).
Similarly, hardware and kernel limits like node_memory_MemTotal_bytes are not going to change.

On a related note, we can drop time series that measure things the cluster doesn't use, such as ipv6 traffic in an ipv4-only cluster.

### Constant until something happens

Some time series measure things that happen rarely. For example, a counter of how many times one of your pods was oomkilled should move
very slowly, if at all. That doesn't make it useless; still, most of the time, the thing it's counting doesn't happen. 

Similarly, some time series are constant unless there is a large volume of particular operations (like during a major upgrade, or
cluster management operations). `kube_configmap_created` or `kube_namespace_created` come to mind.

I definitely want to include time series that reflect "rare events" in the correlation analysis because when they become non-constant,
 often that means something interesting is happening in the cluster and correlation analysis might be especially useful. Maybe `kube_namespace_created` would be ok to drop though; it can be a judgment call.


### Misconfiguration

Some constant time series shouldn't be. Below is a non-exhaustive list of reasons.

#### Histograms
Especially the classic histograms are set up with a pre-configured set of buckets. Depending on the actual value distribution of your time series, a lot of those buckets may be empty. Since classic histograms use one time series per bucket, it is easy to end up with a lot of constant time series.

#### Silent scrape failures disguised as 0 values
This can happen for example with the node-exporter "perf" collector. It is supposed to read hardware performance metrics, but it
cannot do that without the correct capabilities (in this case, CAP_PERFMON).
If it doesn't have the required capabilities, the collector reports 0 values for these metrics: https://perun.au/insights/node-exporter-production/, https://github.com/prometheus/node_exporter/issues/3477.

#### Errors in prometheus rules
Sometimes people write rules that aggregate over metrics such that a missing metric will not cause the rule to fail. That can be fine, but if a metric is renamed or deprecated, this can be hard to spot, and it can lead to the rule reporting inaccurate data. 
A time series being unexpectedly constant would be one possible symptom.

These time series should be fixed, and the correlation system flagging them as constant seems like one way to surface them.

## Conclusions & what next?

Overall, this was a useful exercise for me: I have identified some time series that I can exclude from correlation processing with confidence, and fixed a few misconfigurations along the way. The time series in the _constant until something happens_ category are interesting
because the transition from constantness to non-constantness is interesting in its own right. On a related node, there is another
set of trivially correlated time series, and that is the set of regular counters (roughly, time series whose first derivative is constant).
I think the relevant characteristic here is *entropy*: a time series changing from low to high entropy or vice versa is a signal that 
something potentially interesting has happened. Moreover, time series with very low entropy are often (trivially) correlated with
each other.

So something I want to work on in the future is to apply entropy estimation to time series (for a suitable definition of entropy) and
then limit correlation analysis to time series that are above a certain entropy threshold.



