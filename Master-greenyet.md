### Start with little

You can monitor just based on a HTTP 200 response, if you don't have an elaborate JSON available yet.

### Red is red is yellow

A red component can indicate an overall red system, or leave the general system unaffected (i.e. the overall system could just be yellow). Your service will probably have its own logic for when the overall status should change. Until you implement that (see `color` in https://github.com/cburgmer/greenyet/wiki/Howto#optional), a red component will set a red overall color, and a yellow one overall yellow.

### Monitor your whole lot together

Put in your reverse proxy/load balancer together with your nodes. Most of the times your machines will be green, so only the first entry of the config will be shown per environment (e.g. the reverse proxy, your call). The list unfolds once one machine changes color.

### Visualise the flow to production

Get your environments sorted in the order from dev to prod. Make use of the [environment names](resources/environment_names.yaml) that greenyet knows about to get the right ordering.

### Understand the *time to failure*

The polling interval duration configured in `POLLING_INTERVAL` matches the status page request timeout. Worst case duration for a failure to be reported on the dashboard is the sum of the request timeout/polling time (default 5 seconds) and the dashboard refresh (5 seconds).