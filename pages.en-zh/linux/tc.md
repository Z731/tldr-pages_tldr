# tc

## English introduction

> Show / manipulate traffic control settings.
> More information: <https://manned.org/tc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add constant network delay to outbound packages:

`tc qdisc add dev {{eth0}} root netem delay {{delay_in_milliseconds}}ms`

- EN (no matching Chinese example): Add normal distributed network delay to outbound packages:

`tc qdisc add dev {{eth0}} root netem delay {{mean_delay_ms}}ms {{delay_std_ms}}ms`

- EN (no matching Chinese example): Add package corruption/loss/duplication to a portion of packages:

`tc qdisc add dev {{eth0}} root netem {{corruption|loss|duplication}} {{effect_percentage}}%`

- EN (no matching Chinese example): Limit bandwidth, burst rate and max latency:

`tc qdisc add dev eth0 root tbf rate {{max_bandwith_mb}}mbit burst {{max_burst_rate_kb}}kbit latency {{max_latency_before_drop_ms}}ms`

- EN (no matching Chinese example): Show active traffic control policies:

`tc qdisc show dev {{eth0}}`

- EN (no matching Chinese example): Delete all traffic control rules:

`tc qdisc del dev {{eth0}}`

- EN (no matching Chinese example): Change traffic control rule:

`tc qdisc change dev {{eth0}} root netem {{policy}} {{policy_parameters}}`
