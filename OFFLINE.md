# Running trino-iceberg and opensearch-rag offline

This branch is based on `release-26.11` (SDP 26.11.0). It changes the `trino-iceberg` and
`opensearch-rag` demos so that each one fits into a minikube VM with 16 GB of memory and keeps
working without internet access after it has been installed once.

Each demo gets its own minikube profile. Only one runs at a time.

## What changed

trino-iceberg (`stacks/trino-iceberg/trino.yaml`):

- Trino coordinator memory 4Gi to 2Gi, worker 8Gi to 4Gi.
- The `prepare` init container of both Trino roles is overridden to 256Mi request / 1Gi limit.
  The trino-operator hardcodes 4Gi there, and Kubernetes reserves that for the whole Pod, so
  without the override every Trino Pod blocks at least 4Gi.

opensearch-rag:

- `stacks/opensearch-rag/ollama.yaml`: memory 10Gi/16Gi to 8Gi/10Gi, CPU request 4 to 2, image
  pinned to `ollama/ollama:0.40.19`, models on a PVC instead of an emptyDir, and the postStart
  hook only pulls a model that is missing and never fails the container.
- `stacks/opensearch-rag/jupyterlab.yaml`: home directory on a PVC. The notebook and its Python
  packages (`opensearch-py`) are downloaded once at installation; later starts find them there.
  Image pinned to `scipy-notebook:2026-11-30`.
- `branch` parameter defaults to `release-26.11` instead of `main`.

Both: `stacks/stacks-v2.yaml` and `demos/demos-v2.yaml` point at the manifest files in this
checkout instead of GitHub, so `stackablectl` must be run from the repository root.

## Measured

On minikube (kvm2, 8 vCPU), SDP 26.11.0:

| | trino-iceberg | opensearch-rag |
| --- | --- | --- |
| Memory requests incl. operators and kube-system | about 10.4 GiB | about 13.3 GiB |
| Peak memory during the demo | Trino worker 3.8 GiB, coordinator 1.6 GiB | Ollama 6.7 GiB (llama3.1:8b), OpenSearch 1.4 GiB |
| Demo run | full SQL walkthrough of the docs at TPC-H sf5: under 2 minutes | notebook with 3 questions: about 3.5 minutes |

CPU inference speed depends on the laptop. With fewer than 8 cores, the answers get slower and
the opensearch-rag Pods may not all fit (about 4 cores of requests plus operators).

## Prepare a laptop (needs internet)

Requirements: minikube, kubectl and stackablectl. Run everything from the root of this checkout.

`--listener-class-preset stable-nodes` makes the `external-stable` ListenerClass a NodePort.
stackablectl picks that preset on minikube anyway, the flag only makes it explicit. Without it
(for example when the operators were installed with Helm directly) `external-stable` is a
LoadBalancer, and the Trino coordinator hangs in `Init` with `listener has no addresses yet`.

trino-iceberg:

```sh
minikube start -p trino-iceberg --memory 16g --cpus 8 --disk-size 40g
stackablectl demo install trino-iceberg -s stacks/stacks-v2.yaml -d demos/demos-v2.yaml \
  --listener-class-preset stable-nodes
kubectl get pods -A
```

Wait until every Pod is Running or Completed.

opensearch-rag:

```sh
minikube start -p opensearch-rag --memory 16g --cpus 8 --disk-size 60g
stackablectl demo install opensearch-rag -s stacks/stacks-v2.yaml -d demos/demos-v2.yaml \
  --listener-class-preset stable-nodes
kubectl get pods -A
kubectl exec deploy/ollama -- ollama list
kubectl get job load-embeddings-from-git
```

Wait until every Pod is Running or Completed, `ollama list` shows both `llama3.1:8b` and
`nomic-embed-text:v1.5`, and the Job is Complete. Ollama downloads about 5 GB of models after it
starts; if that download fails, Ollama still becomes Ready, just without the model, so check
`ollama list`. To retry: `kubectl rollout restart deploy/ollama`.

## Prove it works offline (do this before you leave)

For each profile:

```sh
minikube stop -p <profile>
```

Disconnect the laptop from every network (Wi-Fi off, cable out), then:

```sh
minikube start -p <profile>
kubectl get pods -A
kubectl get events -A | grep -i pulling
```

All Pods must become Ready again, and the second command must print nothing: any `Pulling`
event means an image that is not on the laptop. Then run the demo once more.

This test is the only proof. Nothing in this branch has been tested on a machine without
network; the offline behaviour was checked by blocking outbound HTTPS from inside the Pods.

## At the customer

```sh
minikube start -p trino-iceberg
```

To switch demos: `minikube stop -p trino-iceberg && minikube start -p opensearch-rag`.

Endpoints:

- Trino: `minikube service list -p trino-iceberg` shows the NodePort of `trino-coordinator`
  (HTTPS, user `admin`, password `adminadmin`).
- OpenSearch Dashboards: `minikube service list -p opensearch-rag` (user `admin`, password
  `adminadmin`).
- JupyterLab: `kubectl port-forward svc/jupyterlab 8888`, then <http://localhost:8888> with token
  `adminadmin`.

## Things that can go wrong

- After the laptop was off for more than a day, Pods restart on start-up because their TLS
  certificates expired. That takes a few minutes and needs no network.
- The kubelet pulls images one at a time. If a pull hangs (seen once during preparation), every
  other Pod waits behind it. `minikube ssh -p <profile> -- sudo systemctl restart docker cri-docker`
  cleared it.
- A Trino worker waits up to an hour for running queries when it is stopped.
- Reinstalling a demo needs internet: `stackablectl` downloads the release, the Helm charts and
  the images.
- Links to docs.stackable.tech in the notebook output do not open offline.
