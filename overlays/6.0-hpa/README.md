# Stage 6.0: Horizontal Pod Autoscaler

Extend the [HTTPS layer](../5.1-https/README.md) with
CPU-based autoscaling for the Todo List API.

Add resource requests and limits for the API and web UI containers, then create
a `todolist-api-hpa` HorizontalPodAutoscaler. Configure it with a minimum of 2
replicas, a maximum of 8, and a 50% average CPU-utilization target. Configure
scale-up to allow a 100% increase every 15 seconds and scale-down to allow a
50% decrease every 15 seconds after a 60-second stabilization window.

**Let the HPA own the replica count.** The API Deployment from 4.1 defaults to one replica.
From this stage on, the HPA decides how many API Pods run: it starts from its minimum and grows on
demand. So this overlay must leave `spec.replicas` absent from the API Deployment. If an earlier manifest sets it explicitly, remove it. Leaving the field out
of a patch isn't enough, because Kustomize patches merge and don't delete. If the field stays, every
`kubectl apply -k` resets the API to 1 Pod and the HPA immediately scales it back up, so Pods are
killed and recreated on each apply. Hint: a `patches:` entry with a `target:` (the API Deployment)
and an inline JSON patch, `op: remove`, `path: /spec/replicas`. The Helm chart does the same:
with `hpa.enabled`, its API Deployment has no `replicas` field.

This stage requires Metrics Server to provide resource metrics. Include the
HTTPS, Gateway API, web UI, API, and data layers so the autoscaled
application can be deployed with:

```bash
kubectl apply -k .
```

## Test the autoscaler

Needs Metrics Server (`minikube addons enable metrics-server`).

**1. Configuration** (about a minute after `kubectl apply -k`):

```bash
kubectl -n todolist get hpa todolist-api-hpa        # MINPODS 2, MAXPODS 8, TARGETS cpu: N%/50% (not <unknown>)
kubectl -n todolist describe hpa todolist-api-hpa   # Conditions: AbleToScale True, ScalingActive True
kubectl -n todolist get deployment todolist-api     # 2/2 while idle
```

If `ScalingActive` is `False`, its reason says why: `missing request for cpu` (no CPU request
on the API container), `failed to get cpu utilization` (Metrics Server missing or not ready
yet), or a target that can't be found (wrong `scaleTargetRef`).

**2. Behavior under load** (about five minutes). [`test-api-load-job.yaml`](test-api-load-job.yaml)
runs 4 Pods with 16 threads each that call `GET /todos` for three minutes. Like the 4.1 test
Jobs, it is not in `kustomization.yaml`; start it with `kubectl create`:

```bash
kubectl -n todolist get hpa todolist-api-hpa -w                 # second terminal: watch REPLICAS
kubectl create -f overlays/6.0-hpa/test-api-load-job.yaml
kubectl -n todolist describe hpa todolist-api-hpa               # Events: New size: ...; cpu ... above target
kubectl -n todolist logs -l app=todolist,tier=test --tail 1     # requests/s each load Pod reached
kubectl delete jobs -n todolist -l app=todolist,tier=test
```

Pass: REPLICAS rises above 2 within about two minutes, and drops back to 2 within about two
minutes after the Job ends (60-second window, then halving every 15 seconds). If it doesn't
scale out, the load is too light for your machine: raise `parallelism` or `THREADS` in the Job.
The final-project script (`scripts/test-final-project.sh`) repeats the configuration check on
your Helm release.

**Question.** The load Job calls the API inside the cluster (`http://todolist-api:8080/todos`), not
through the Gateway. Would the same test work through the Gateway (`/api/v1/todos`)? Which address
would the Job Pods use (can they resolve `todolist.bennyro.local`?), what would the Gateway change
on the way, and would the HPA react the same way? Which other component would carry part of the load?

## Local validation settings

The API uses CPU request `50m`, CPU limit `100m`, memory request `64Mi`, and memory limit `128Mi`. The web UI uses CPU request `20m` and CPU limit `100m` with memory request `128Mi` and memory limit `256Mi`. The CPU limit and initial request follow the classroom HPA example. Local validation increased the API request from `20m` to `50m`, making the HPA target `25m` per API Pod at 50% utilization. This reduces sensitivity to small CPU fluctuations while testing scale-down.

Enable Metrics Server with `minikube addons enable metrics-server`. In this Minikube environment, the addon initially sampled every 60 seconds and the observed return to two replicas took about 170 seconds after the load Job completed. Set the existing `--metric-resolution` argument to `15s` in `kube-system/deployment/metrics-server` for the course timing check. The HPA retains the scaling policies specified above.

The API Deployment already omits `spec.replicas`, so this overlay preserves HPA ownership without a removal patch. The load Job is run separately from Kustomize.
