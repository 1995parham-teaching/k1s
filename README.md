# k1s

<p align="center">
  <img src=".github/assets/banner.webp" alt="k1s: a panda captain with four boxes on a boat, and a crane brings a new one" width="880">
</p>

<p align="center">
  <a href="https://github.com/1995parham-teaching/k1s/actions/workflows/ci.yaml"><img src="https://img.shields.io/github/actions/workflow/status/1995parham-teaching/k1s/ci.yaml?branch=main&style=flat-square&label=ci" alt="ci"></a>
  <a href="https://github.com/1995parham-teaching/k1s/blob/main/go.mod"><img src="https://img.shields.io/github/go-mod/go-version/1995parham-teaching/k1s?style=flat-square" alt="go"></a>
  <a href="https://github.com/1995parham-teaching/k1s/pkgs/container/k1s"><img src="https://img.shields.io/badge/image-ghcr.io-ef4444?style=flat-square" alt="image"></a>
  <a href="https://github.com/1995parham-teaching/k1s"><img src="https://img.shields.io/github/stars/1995parham-teaching/k1s?style=flat-square&color=facc15" alt="stars"></a>
</p>

Your first program on Kubernetes, in five steps. `k1s` is a tiny server in Go that says hello and tells you which copy of it answered, so you can **see** what Kubernetes does.

*K8s* has eight letters between the K and the s. This one has only one: an E.

- 👀 **See load balancing**: ask again, and another copy answers.
- 💥 **Break it on purpose**: one request makes a copy sick, and Kubernetes heals it.
- 📄 **Small files**: short manifests, one idea in each.

## 🗺️ What you will build

```mermaid
flowchart LR
  U([you]) --> I[Ingress]
  I --> S[Service]
  S --> A[Pod 1]
  S --> B[Pod 2]
  S --> C[Pod 3]
  M[ConfigMap] -. greeting .-> A & B & C
  classDef net fill:#2563eb,stroke:#1e3a8a,color:#fff
  classDef pod fill:#facc15,stroke:#a16207,color:#1c1917
  classDef conf fill:#ef4444,stroke:#991b1b,color:#fff
  class I,S net
  class A,B,C pod
  class M conf
```

## 🧰 Before you start

You need a cluster and `kubectl`. On your own computer, [k3d](https://k3d.io) makes a cluster inside Docker, with an Ingress controller ready:

```bash
k3d cluster create k1s --port "8080:80@loadbalancer"
```

[MicroK8s](https://microk8s.io/docs) is good too; turn on its `dns` and `ingress` add-ons.

Then get the files, and make a namespace for them:

```bash
git clone https://github.com/1995parham-teaching/k1s
cd k1s/deployments/k8s
kubectl create namespace k1s
kubectl config set-context --current --namespace k1s
```

## 🚀 Step by step

### 1. ConfigMap: the settings

```bash
kubectl apply -f k1s-config-map.yaml
kubectl get configmaps
```

It holds a `config.yaml` with the greeting. The next step puts that file inside each Pod.

### 2. Deployment: three copies of the server

```bash
kubectl apply -f k1s-deployment.yaml
kubectl rollout status deployment k1s
kubectl get pods
```

You should see three Pods with the status `Running`.

### 3. Service: one name for all of them

```bash
kubectl apply -f k1s-svc.yaml
kubectl run test -it --rm --restart=Never --image alpine -- sh
```

You're now inside the cluster. Ask a few times, and look at the name in the answer:

```bash
wget -qO- http://k1s:1378
```

```text
Say hello with config file from k1s-5c74b495cc-6c8ds to Raha
```

The name changes, because the Service shares the requests between the Pods. Leave with `exit`.

### 4. Ingress: a door from outside

```bash
kubectl apply -f k1s-ingress.yaml
curl -H 'Host: k1s.localhost' http://127.0.0.1:8080/
```

Port 8080 is the one from the `k3d` command. An Ingress needs an [Ingress controller](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/), and k3d brings one. Wait a few seconds if the first answer is an error.

### 5. Break it, and watch

Watch the events in a second terminal:

```bash
kubectl get events --watch
```

Then make one copy sick:

```bash
curl -H 'Host: k1s.localhost' http://127.0.0.1:8080/die
```

Its health check stops answering. After three failed checks, Kubernetes starts that container again, and `kubectl get pods` shows one restart.

### Clean up

```bash
k3d cluster delete k1s
```

<details>
<summary>The other two files</summary>

- `k1s-rs.yaml` is a ReplicaSet, the part that keeps three copies alive. A Deployment makes one for you, so use this file only to see it alone, and delete the Deployment first.
- `k1s-public-ingress.yaml` is a second Ingress with a public name. Put your own domain in it.

</details>

## 🐹 The server

| Path | What it does |
| --- | --- |
| `GET /` | Says hello, with the name of the Pod |
| `GET /healthz` | 204 while the server is healthy |
| `GET /die` | Makes the server sick, for step 5 |

Run it without Kubernetes:

```bash
go run . server
curl http://127.0.0.1:1378/
```

The settings come from `config.yaml`, and the environment wins over it. Try `K1S_SERVER_GREETING=salam go run . server`. Tests run with `go test ./...`.

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
