# OpenShift

Learning notes and Kubernetes/OpenShift manifests, exercised against a local
OpenShift cluster (CRC). Covers a standalone NGINX Pod, a Service, Deployments,
and a MySQL Deployment whose configuration is injected from a Secret — along
with the `oc` commands used and the common syntax mistakes made along the way.

## Contents

| File | Resource | Description |
| --- | --- | --- |
| `pod.yml` | `Pod/nginx-app` | Standalone NGINX pod (container port 8080) |
| `service.yml` | `Service/nginx-application` | `NodePort` service, port 80 → targetPort 8080, selector `app: nginx` |
| `deployment.yml` | `Deployment/nginx-application` | NGINX Deployment, 2 replicas (`app: nginx`) |
| `mysql-deployment.yml` | `Deployment/mysql` | MySQL Deployment (port 3306); env vars come from a Secret via `secretKeyRef` (renamed from `deployment-mysql.yml`) |
| `mysql-service.yml` | `Service/mysql-service` | MySQL Service, `ClusterIP` port 3306, selector `app: mysql` |
| `mysql-configmap.yml` | `ConfigMap/mysql-configmap` | MySQL ConfigMap (`mysql_host: mysql`) — created but not yet consumed by any manifest |
| `phpmyadmin-deployment.yml` | `Deployment/phpmyadmin` | phpMyAdmin Deployment (port 80), `PMA_HOST` env — see caveats in [phpMyAdmin](#8-phpmyadmin) |
| `mysql-secret.yml` | `Secret/mysql-secret` | **Local only — gitignored, never commit.** See [MySQL Secret](#mysql-secret) |

## Prerequisites

A reachable OpenShift cluster and the `oc` CLI, logged in:

```sh
oc whoami            # confirm you are logged in
oc project           # show the current project/namespace
oc get pods          # baseline: whatever is already running
```

The commands below were run in the `default` namespace.

## Run it locally — or in the Red Hat Developer Sandbox

Two free ways to get a cluster for these manifests:

### Option A: OpenShift Local (CRC) on your own machine

[Red Hat OpenShift Local](https://developers.redhat.com/products/openshift-local/overview)
(formerly Red Hat CodeReady Containers, `crc`) runs a single-node OpenShift
Container Platform cluster in a VM on your laptop (macOS, Windows, or Linux),
so the manifests in this repo run exactly as they did when these notes were
written — the node shows up as `crc` in `oc get pods -o wide`.

Minimum resources for the OpenShift Container Platform preset are roughly
4 physical CPU cores, 10.5 GB free memory, and 35 GB disk space (see the
[CRC installation docs](https://crc.dev/docs/installing/) for current
requirements, including macOS 15+ on Macs).

```sh
# 1. Create a free Red Hat account, then download OpenShift Local for your OS
#    from the link above. Also copy/download your pull-secret.txt — `crc start`
#    needs it. On macOS/Windows, run the guided installer from the archive.

# 2. One-time host setup (downloads/caches the VM image in ~/.crc;
#    may ask for your sudo password)
crc setup

# 3. Start the cluster (prompts for the pull secret if not passed with -p)
crc start -p ~/Downloads/pull-secret.txt

# 4. `crc start` prints the web console URL
#    (https://console-openshift-console.apps-crc.testing) and the
#    kubeadmin/developer passwords — don't commit those anywhere.
#    Point `oc` at the cluster and log in:
eval $(crc oc-env)
oc login -u developer https://api.crc.testing:6443

#    ...or log in as the cluster administrator. `crc start` generates the
#    kubeadmin password and stores it in ~/.crc/machines/crc/:
oc login https://api.crc.testing:6443 -u kubeadmin \
  -p "$(cat ~/.crc/machines/crc/kubeadmin-password)"

# 5. Day-to-day lifecycle
crc status           # is the cluster up?
crc stop             # shut the VM down (keep the data)
crc delete           # tear the instance down (e.g. before upgrading crc)
```

#### SSH into the CRC node

The single CRC VM also accepts SSH (user `core`, forwarded port 2222). This is
handy for looking at the node itself — journal/system services, files under
`/etc`, `podman` — things `oc` doesn't reach:

```sh
ssh -i ~/.crc/machines/crc/id_ed25519 -p 2222 core@127.0.0.1
```

`crc` can run the same SSH for you without remembering the key path or port:

```sh
crc ssh                  # interactive shell on the node
crc ssh -- systemctl status   # run a single command on the node
```

Notes:

- This is a single-node, ephemeral learning cluster: control plane and worker
  run on the same VM, and it does not behave like a production multi-node
  cluster (no automatic updates, no nested virtualization).
- Because it is local, your work survives until you `crc delete` — unlike the
  Sandbox below, there is no 30-day clock.

### Option B: Red Hat Developer Sandbox (hosted, 30 days at a time)

If your laptop can't run a VM, the
[Red Hat Developer Sandbox](https://developers.redhat.com/developer-sandbox)
gives you a free, no-credit-card-required OpenShift environment on a shared,
multi-tenant Red Hat cluster, pre-configured with developer tools (Helm
catalog, builder images, OpenShift Dev Spaces, pipelines, and more).

**The catch: a Sandbox is active for 30 days at a time, and when the trial
expires its resources are deleted** — pods, deployments, everything in the
environment goes away. Plan around it:

- The sandbox provides a fixed developer project/namespace
  (typically `<your_username>-dev`); unlike a local CRC cluster you don't
  create projects freely. Use that namespace for the commands in this repo.
- Keep the source of truth in git (that's what this repo is for): when a
  trial ends, start a fresh 30-day sandbox and re-apply the manifests with
  the same `oc create -f ...` / `oc apply -f ...` commands below.
- Export anything not in git *before* the trial expires
  (`oc export` / `oc get ... -o yaml`), then re-import it into the next
  sandbox. A sandbox can be renewed/restarted after it expires — see the
  [Sandbox FAQ](https://developers.redhat.com/developer-sandbox/FAQ).
- Per the FAQ, individual pods are also automatically deleted after
  12 consecutive hours (start a new one as needed), so don't treat a sandbox
  pod as long-lived storage.

| | OpenShift Local (`crc`) | Developer Sandbox |
| --- | --- | --- |
| Where it runs | VM on your laptop | Red Hat-hosted shared cluster |
| Cost / limits | Free with a Red Hat account; limited by your machine | Free, no credit card; quota-limited per user |
| Lifetime | Until you stop/delete it | **30 days, then resources are deleted** |
| Projects | Create freely, like the sessions in this repo | Fixed `<username>-dev` (and `-stage`) projects |
| Best for | Reproducing these notes offline, repeatedly | Trying OpenShift without installing anything |

## Projects (namespaces)

OpenShift projects are Kubernetes namespaces. Everything in the sessions
below ran in the `default` project:

```sh
oc projects          # list all projects; the current one is marked with *
oc project           # show the current project: Using project "default".
oc project default   # switch to a project
oc new-project <name>            # create a project (your own CRC cluster;
                                 # the hosted Sandbox only gives fixed ones)
oc get pods --project <name>     # target another project without switching
```

## 1. Pod

```sh
oc create -f pod.yml
# pod/nginx-app created

oc get pods
# NAME        READY   STATUS    RESTARTS   AGE
# nginx-app   1/1     Running   0          5s

oc get pods -w       # watch: stream pod status changes (exit with Ctrl-C)
oc get pods -o wide  # wide: also show IP and NODE (crc in this cluster)
```

Delete it by file:

```sh
oc delete -f pod.yml
# pod "nginx-app" deleted from default namespace
```

> **Mistakes seen in this session**
>
> - `oc delete pod.yml` → `error: the server doesn't have a resource type "pod"`.
>   A filename is not a resource — use `-f pod.yml`.
> - `oc delete nginx-app` → `error: the server doesn't have a resource type "nginx-app"`.
>   Deleting by name requires the resource type first: `oc delete pod nginx-app`.
> - Pressing `Ctrl-Z` during `oc get pods -w` *suspends* the command (`[1] + suspended`)
>   instead of exiting. Use `Ctrl-C`.

## 2. Service

```sh
oc create -f service.yml
# service/nginx-application created

oc get service       # `oc get services` works too
# NAME                TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
# nginx-application   NodePort   10.217.4.38    <none>        80:32119/TCP   4s
```

Here port 80 on the Service maps to the assigned NodePort (`32119` in this run —
the port number is allocated by the cluster and will differ each time).

```sh
oc delete -f service.yml
# service "nginx-application" deleted from default namespace
```

## 3. Deployment (NGINX)

```sh
oc create -f deployment.yml
oc get deployment
oc get pods
```

The Deployment owns its pods, which get generated names such as
`nginx-app-7698bbc4f-lv6nn`. Deleting one of those pods does **not** remove the
app — the Deployment immediately recreates it with a new suffix:

```sh
oc delete pod nginx-app-7698bbc4f-lv6nn
oc get pods
# NAME                        READY   STATUS    RESTARTS   AGE
# nginx-app-7698bbc4f-mgjqh   1/1     Running   0          6s   <-- replacement pod
```

To remove the app entirely, delete the Deployment:

```sh
oc delete deployment nginx-application
oc get pods          # No resources found in default namespace.
oc get deployment    # No resources found in default namespace.
```

## 4. Deleting everything in the namespace

Several attempts failed before the right form was identified:

```sh
oc delete all -all        # error: unknown shorthand flag: 'a' in -all
oc delete all             # error: resource(s) were provided, but no name was specified
oc delete all, svc, pods, deployment --all
                          # error: arguments in resource/name form must have a single resource and name
```

The correct "`all`" form needs a name **or** `--all` (two dashes), with no
comma-separated type list after `all`:

```sh
oc get all                # preview what exists first!
oc delete all --all       # deletes every resource in the "all" category
```

> ⚠️ `oc delete all --all` is destructive for the current namespace. Prefer
> deleting by file (`oc delete -f <file>.yml`) or by type-and-name
> (`oc delete pod <name>`) while learning.

## 5. MySQL Deployment

Created imperatively first:

```sh
oc create deployment mysql --image=mysql
# deployment.apps/mysql created

oc get pods
# NAME                    READY   STATUS    RESTARTS      AGE
# mysql-9768f5dfd-ll2hj   0/1     Error     2 (25s ago)   54s
```

The pod stayed `Error`/`Pending`: the image alone is not enough — MySQL needs
its `MYSQL_*` environment variables, which `mysql-deployment.yml` supplies
from a Secret (next section). The flags above belong to *create*; on delete:

```sh
oc delete deployment mysql --image=mysql
# error: unknown flag: --image

oc delete deployment mysql
# deployment.apps "mysql" deleted from default namespace
```

Then recreated declaratively. If a Deployment with that name already exists,
creation fails with `AlreadyExists` — delete it first, or use `oc apply`:

```sh
oc create -f mysql-deployment.yml
# Error from server (AlreadyExists): deployments.apps "mysql" already exists

oc delete deployment mysql
oc create -f mysql-deployment.yml
# deployment.apps/mysql created

oc get pods
# NAME                     READY   STATUS    RESTARTS   AGE
# mysql-7574bbf6ff-5tzh9   1/1     Running   0          5s
```

## 6. MySQL Secret

`mysql-deployment.yml` reads four values from Secret `mysql-secret`. The keys
must match **exactly**:

| Key | Consumed as |
| --- | --- |
| `MYSQL_ROOT_PASSWORD` | `MYSQL_ROOT_PASSWORD` |
| `MYSQL_DATABASE` | `MYSQL_DATABASE` |
| `MYSQL_USER` | `MYSQL_USER` |
| `MYSQL_PASSWORD` | `MYSQL_PASSWORD` |

For a `data:` block, values are base64-encoded (encoding, not encryption):

```sh
printf '%s' '<password>' | base64
```

Then create the (gitignored) local file and apply it — ideally *before*
creating the MySQL Deployment, so the pod starts cleanly:

```sh
oc create -f mysql-secret.yml
# secret/mysql-secret created

oc get secret
# NAME                       TYPE                      DATA   AGE
# mysql-secret               Opaque
```

> The committed `.gitignore` excludes `*secret*.yml`, so this file stays
> local and is never pushed. An equivalent approach that avoids a Secret file
> entirely:
>
> ```sh
> oc create secret generic mysql-secret \
>   --from-literal=MYSQL_ROOT_PASSWORD='<password>' \
>   --from-literal=MYSQL_DATABASE='<database>' \
>   --from-literal=MYSQL_USER='<user>' \
>   --from-literal=MYSQL_PASSWORD='<password>'
> ```

## 7. MySQL Service and ConfigMap

The MySQL Deployment alone is only reachable from inside the cluster —
a Service gives it a stable ClusterIP/DNS name:

```sh
oc create -f mysql-deployment.yml
# deployment.apps/mysql created

oc create -f mysql-service.yml
# service/mysql-service created

oc get service
# NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
# mysql-service   ClusterIP   10.217.4.133   <none>        3306/TCP   6s
```

`mysql-service.yml` is a plain ClusterIP Service (no `type:`/`targetPort:`):
it selects `app: mysql` — matching the pod template labels in
`mysql-deployment.yml` — and exposes port 3306, which is also the
containerPort, so it forwards straight to the MySQL container.

A ConfigMap was created next:

```sh
oc create -f mysql-configmap.yml
# configmap/mysql-configmap created

oc get cm            # `cm` is the short name for configmaps
# NAME                DATA   AGE
# mysql-configmap     1      9s
```

`mysql-configmap.yml` currently holds one key, `mysql_host: mysql`. Two
caveats as written:

- **Nothing consumes it yet** — no manifest references it with
  `envFrom`/`configMapKeyRef`, so creating it has no effect on the MySQL pod.
- **The value doesn't match the Service just created.** Pods reach MySQL via
  the Service DNS name, which is `mysql-service`, not `mysql`
  (watch for the same mismatch in phpMyAdmin below).

## 8. phpMyAdmin

`phpmyadmin-deployment.yml` adds a phpMyAdmin Deployment intended to
administer MySQL through the UI:

```sh
oc create -f phpmyadmin-deployment.yml
oc get deployment
oc get pods
```

As written originally, it set `MYSQL_ROOT_PASSWORD` (hard-coded value) and
`PMA_HOST: mysql`, exposing container port 80. Caveats before relying on it —
same mismatches as above:

- `PMA_HOST` should be the Service name **`mysql-service`**, not `mysql`.
  _Fixed in `phpmyadmin-deployment.yml`._
- The hard-coded password value is the base64 *string*; used as a plain
  `value:` it is sent literally, and it is also committed to git. Prefer
  `valueFrom.secretKeyRef` against `mysql-secret`, like
  `mysql-deployment.yml` does. _Also fixed: the Deployment now reads
  `MYSQL_ROOT_PASSWORD` from `mysql-secret` (recreate the Deployment with
  `oc delete deployment phpmyadmin && oc apply -f phpmyadmin-deployment.yml`
  — a plain `oc apply` over the old object merges the old `value:` with the
  new `valueFrom:` and is rejected as invalid)._
- A phpMyAdmin Service now exists: `phpmyadmin-service.yml` (NodePort,
  mapped to `32148` when created). NodePort is not forwarded to the macOS
  host by CRC, so from the host use
  `oc port-forward svc/phpmyadmin 8080:80` and open http://localhost:8080.

## 9. Persistent Volume for MySQL data

Pods and Deployments are ephemeral: when a MySQL pod is deleted (or evicted
under node pressure, see Troubleshooting below), everything in its container
writable layer — including the MySQL data directory — is lost with it, because
`mysql-deployment.yml` defines no volumes. A PersistentVolume (PV) provides
storage whose lifecycle is independent of any pod.

`persistent-volume.yml` (new) defines a cluster-scoped, statically provisioned
PV backed by an NFS share. **The values are examples only**, copied from a
[YouTube tutorial](https://www.youtube.com/watch?v=7prd-nSw-IU&list=PLOKCW4JeWeFzsff9Fs4unztpZ6SGc-rms&index=22):
no NFS server has been set up for this project yet and nothing has been
created from this file. Replace the server, path, and size with your own
storage before applying it:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv
spec:
  storageClassName: static
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  nfs:
    server: 192.168.37.128
    path: /var/nfs
```

Reasoning and caveats:

- **A PV alone cannot be used by a pod.** A PersistentVolumeClaim (PVC) must
  bind to it, matching `storageClassName`, capacity, and access modes. The
  companion `mysql-pvc.yml` (new) requests exactly this PV
  (`storageClassName: static`, `1Gi`, `ReadWriteOnce`). Binding is 1:1: one
  PVC claims one PV. `static` bypasses dynamic provisioning, so the PVC must
  name the class explicitly or it will not bind to this hand-made PV.
- **Create order:** PV first, then PVC, then (next step, not yet wired into
  `mysql-deployment.yml`) mount the PVC in the MySQL pod template at the
  MySQL data directory, e.g. add `volumeMounts: [{name: mysql-data,
  mountPath: /var/lib/mysql}]` to the container and `volumes:
  [{name: mysql-data, persistentVolumeClaim: {claimName: mysql-pvc}}]` to
  the pod spec, then `oc apply -f mysql-deployment.yml`. Until the PVC
  exists and is `Bound`, a pod mounting it stays `Pending`.
- **NFS reachability is not yet verified — and the server is a placeholder.**
  `192.168.37.128` came from the tutorial and may not exist on your network.
  Once you point `server:`/`path:` at an NFS share you control, the CRC guest
  must be able to reach it and the export must allow the guest subnet. Test
  from inside the cluster before relying on it (e.g. a throwaway pod running
  `nc -vz <your-server> 2049`).
- **Reclaim policy** defaults to `Retain` for a hand-created PV: deleting
  the PVC leaves the PV in `Released` state and the NFS data in place until
  both are removed manually. Reusing it for a new PVC then requires clearing
  the old claim.
- **Size:** 1Gi is a starting point for learning MySQL; watch
  `oc get pv,pvc` and MySQL growth before trusting it with real data.

Commands:

```sh
crc start   # once, if the cluster is stopped
oc create -f persistent-volume.yml   # PV "pv" (cluster-scoped, created once)
oc create -f mysql-pvc.yml           # PVC "mysql-pvc" -> binds PV "pv"
oc get pv,pvc                        # pv Available/Bound, mysql-pvc Bound
# then mount it in mysql-deployment.yml as above and:
oc apply -f mysql-deployment.yml
oc get pods -w                       # MySQL pod should reach Running
```

### As set up locally (Dec 23) — hostPath PV for nginx, dynamic PVC for MySQL

The NFS example above was adapted for single-node CRC (no NFS server exists
here): `persistent-volume.yml` now backs PV `pv` with a `hostPath` directory
inside the CRC VM (`/var/lib/pv-nginx`, `DirectoryOrCreate`). Two storage
paths are in use at once:

- **Static (tutorial flow):** PV `pv` (`storageClassName: static`, 1Gi,
  RWO) → `nginx-pvc.yml` PVC (same class/capacity) → **Bound**. The nginx
  Deployment mounts it at `/usr/share/nginx/html`.
- **Dynamic:** `mysql-pvc.yml` omits `storageClassName`, so the cluster
  default `crc-csi-hostpath-provisioner` provisions a PV on first use
  (`WaitForFirstConsumer` — the PVC stays `Pending` until a pod consuming it
  is scheduled). `mysql-deployment.yml` mounts it at `/var/lib/mysql`.

`nginx.yml` needed three fixes before it would run: `appVersion:` →
`apiVersion:`, the `volumeMounts` name (`nginx-vol`) did not match any
volume (was `nginx-config-volume`), and `containerPort: 8080` → `80`
(nginx's default listen port).

`nginx-secret.yml` (`auth.key`) and `nginx-configmap.yml` (`nginx.extra`)
are tutorial examples, applied to the cluster but **not yet consumed as
functional nginx config** — `nginx.extra` is not a valid nginx directive, so
do not mount it as the main config. `nginx-deploy-secret.yml` is the nginx
Deployment variant that mounts all three volumes (`/etc/authkey` from the
Secret, `/etc/extra` from the ConfigMap, `/usr/share/nginx/html` from the
PVC); its `selector:` had to sit under `spec:` (a top-level `selector:` is
ignored and the apply then fails on the immutable selector), and the PVC
volume needed its own `volumeMount`. Because the filename matches the
`*secret*.yml` gitignore rule but the file contains no secret values (only
references), it is force-added to git (`git add -f nginx-deploy-secret.yml`);
`nginx-secret.yml` itself stays local and ignored.

```sh
oc apply -f persistent-volume.yml   # pv (hostPath, static)
oc apply -f nginx-pvc.yml           # binds pv
oc apply -f mysql-pvc.yml           # dynamic, Pending until MySQL pod schedules
oc apply -f nginx-secret.yml        # example Secret (gitignored locally)
oc apply -f nginx-configmap.yml     # example ConfigMap
oc apply -f nginx.yml               # or nginx-deploy-secret.yml for all mounts
oc apply -f mysql-deployment.yml    # now mounts mysql-pvc at /var/lib/mysql
oc rollout status deployment/nginx
oc get pv,pvc                       # both PVCs Bound
oc describe pod -l app=nginx        # Mounts: /etc/authkey, /etc/extra, html
```

Persistence was verified for MySQL: a row inserted via a throwaway client
pod (`oc run … -- mysql -h mysql-service …`) was still there after deleting
the MySQL pod and letting the Deployment recreate it on the same PVC.
(`oc exec` cannot be used for this in this cluster — the
`validate-exec.devworkspace-controller` webhook has no endpoints — so the
client-pod pattern above is the workaround.)

Note on capacity: after provisioning, the dynamic MySQL PV reported 30Gi
despite the 1Gi request — the CRC hostpath CSI provisioner does not size the
backing PV from the request the way a cloud provisioner would. Guest disk
space is the real limit.

## 10. Logging in to pods and inspecting volumes

### Get into a pod / run commands in it

```sh
oc get pods -w                                   # watch pod status
oc exec -it pod/<pod-name> -- /bin/bash          # shell in the pod (bash images)
oc exec pod/<pod-name> -- ls -la /usr/share/nginx/html
oc exec pod/<pod-name> -- cat /etc/nginx/nginx.conf
# MySQL client against the database:
oc exec pod/<mysql-pod> -- mysql -uroot -p'<root-password>' appdb
```

**Exec webhook fix (applied Dec 23):** `oc exec` originally failed with
`failed calling webhook "validate-exec.devworkspace-controller.svc":
no endpoints available`, because every DevWorkspace webhook pod was dead.
Fixed by removing only the `validate-exec` webhook from the
`controller.devfile.io` ValidatingWebhookConfiguration (backup first; the
`validate-devfile` webhook was left in place):

```sh
oc get validatingwebhookconfiguration controller.devfile.io -o yaml \
  > /tmp/controller.devfile.io.webhook.bak.yaml
oc get validatingwebhookconfiguration controller.devfile.io -o json \
  | python3 -c "import sys,json; d=json.load(sys.stdin); d['webhooks']=[w for w in d['webhooks'] if not w['name'].startswith('validate-exec')]; json.dump(d,sys.stdout)" \
  | oc replace -f -
```

If exec ever breaks again, a throwaway client pod is the fallback (used for
the persistence test in §9):

```sh
oc run mysql-client --image=mysql --restart=Never \
  --env="MYSQL_ROOT_PASSWORD=<root-password>" \
  -- sh -c 'mysql -h mysql-service -uroot -p"$MYSQL_ROOT_PASSWORD" appdb -e "SHOW TABLES;"'
oc logs pod/mysql-client
oc delete pod mysql-client --grace-period=0 --force
```

Logs and node access:

```sh
oc logs deploy/mysql --tail=100        # logs (follows the Deployment's pod)
oc logs -f pod/<pod-name>              # stream logs
oc logs pod/<pod-name> --previous      # logs from the previous crash
# Shell on the CRC VM itself (node-level inspection: df, crictl, journalctl):
ssh -i ~/.crc/machines/crc/id_ed25519 -p 2222 core@127.0.0.1
```

Web UIs from the host (NodePort/ClusterIP are not forwarded by CRC, so
port-forward first): `oc port-forward svc/phpmyadmin 8080:80`, then open
http://localhost:8080 and log in as `root` with the `mysql-secret` root
password.

### Worked example: write a file into a mounted volume

Interactive session in the nginx pod, writing into the `nginx-pvc` mount:

```sh
oc exec -it pod/<nginx-pod> sh
cd /usr/share/nginx/html
pwd                                                          # /usr/share/nginx/html
touch volume-test.txt
echo "hello-from-volume-created-via-oc-exec" > volume-test.txt
ls -la                                                       # volume-test.txt present
cat volume-test.txt
curl -s http://127.0.0.1/volume-test.txt                     # nginx serves the PVC file (HTTP 200)
exit
# A brand-new exec session still sees it (it lives on the volume, not the pod):
oc exec pod/<nginx-pod> -- ls -la /usr/share/nginx/html
# And the same file is at the PV's backing location on the node:
ssh -i ~/.crc/machines/crc/id_ed25519 -p 2222 core@127.0.0.1 \
  'ls -la /var/lib/pv-nginx; cat /var/lib/pv-nginx/volume-test.txt'
```

Two permission gotchas hit on the first attempt, both fixed at the backing
directory on the node (`/var/lib/pv-nginx`):

1. `touch: Permission denied` — OpenShift may run the container as a
   non-root UID while the directory is root-owned `755`. Fix:
   `sudo chmod 777 /var/lib/pv-nginx` (proper pods would instead set
   `securityContext.fsGroup` or an init container to own the directory).
2. Still `Permission denied` as root with `777` — SELinux: `hostPath`
   volumes are not relabeled for the pod's MCS categories. Fix by matching
   the pod's label, e.g. `sudo chcon -Rt svirt_sandbox_file_t -l s0 /var/lib/pv-nginx`
   (pod context: `cat /proc/self/attr/current` inside the pod).

For MySQL the same pattern applies with a twist — don't `touch` files in
`/var/lib/mysql` (it is the live datadir: `appdb/`, `ibdata*`, binlogs).
Just look: `oc exec pod/<mysql-pod> -- sh -c 'df -h /var/lib/mysql; ls /var/lib/mysql'`.

### Look at volumes (PV / PVC and where they are mounted)

```sh
oc get pv                              # all PersistentVolumes (cluster-scoped)
oc get pvc                             # PVCs in the current namespace
oc get pv,pvc                          # both together; check STATUS=Bound and CLAIM
oc get storageclass                    # classes available (static vs dynamic)
oc describe pv pv                      # backing store, claim ref, reclaim policy
oc describe pvc mysql-pvc              # bound volume, capacity, events
oc describe pvc nginx-pvc
```

Inside the live manifests — which volumes a pod/pod-template has and where
they are mounted:

```sh
oc describe pod <pod-name>             # "Volumes:" and container "Mounts:" sections
oc get pod <pod-name> -o yaml | grep -A30 -E '^    volumes:'
oc get deployment mysql -o yaml | grep -A20 -E '^      volumes:'
oc get deployment nginx -o yaml | grep -A20 -E '^      volumes:'
```

And from inside the pod / on the node, confirm the contents and backing path:

```sh
oc exec pod/<mysql-pod> -- df -h /var/lib/mysql
oc exec pod/<mysql-pod> -- ls -la /var/lib/mysql
oc exec pod/<nginx-pod> -- ls -la /usr/share/nginx/html /etc/authkey /etc/extra
# hostPath PV backing directory (static pv -> nginx-pvc), inside the VM:
ssh -i ~/.crc/machines/crc/id_ed25519 -p 2222 core@127.0.0.1 'ls -la /var/lib/pv-nginx'
# dynamically provisioned PVs: backing path is under the CSI hostpath
# provisioner's data root on the node — see `oc describe pv <pvc-uuid-name>`.
```

## 11. Troubleshooting: hundreds of Evicted MySQL pods

In a later session `oc get pods` listed *hundreds* of
`mysql-7574bbf6ff-*` pods, nearly all `Evicted` (plus some
`ContainerStatusUnknown`/`Error`), aged from 12h to 40h, with only one
`Running`:

- **Evicted** means the kubelet on the (single CRC) node terminated the pod
  — typically node pressure (disk/memory/PID) or the node going away
  (`ContainerStatusUnknown` is what a disappeared kubelet leaves behind).
- Because a **Deployment** owns them, Kubernetes keeps creating a
  replacement pod for every evicted one — so a failing/evicting app
  accumulates a long list over hours instead of failing once.

Diagnose before deleting anything:

```sh
oc get pods | grep -c Evicted        # how bad is it?
oc describe node crc                 # pressure conditions (DiskPressure etc.)
oc describe pod <a-recent-mysql-pod> # Events section says why it was evicted
oc get events --sort-by=.lastTimestamp | tail
```

Cleanup that worked in this session — deleting the Deployment by file
removed it *and* every pod it owned, evicted ones included:

```sh
oc delete -f mysql-deployment.yml
# deployment.apps "mysql" deleted from default namespace

oc get pods        # No resources found in default namespace.
oc get deployment  # No resources found in default namespace.
```

Recreating it produced a single fresh pod, this time stuck in
`ContainerCreating` — check `oc describe pod <name>` for the reason (image
pull, or the Secret still defining only 3 keys vs. the 4 the Deployment
requires: `oc get secret` showed `mysql-secret ... DATA 3`).

Related shortcut used in the same session: resource *short names* work
anywhere a type does, e.g. deleting the pre-existing `nginx-app` Service:

```sh
oc delete svc nginx-app
# service "nginx-app" deleted from default namespace
```

## Cleanup cheatsheet

```sh
oc delete -f pod.yml                 # by file — safest while learning
oc delete -f service.yml
oc delete -f deployment.yml
oc delete -f mysql-deployment.yml
oc delete -f mysql-service.yml
oc delete -f mysql-configmap.yml
oc delete -f phpmyadmin-deployment.yml
oc delete -f mysql-pvc.yml            # releases PV "pv"; NFS data remains (Retain)
oc delete -f persistent-volume.yml    # only after the PVC above is deleted
oc delete pod <name>                 # by type + name
oc delete deployment <name>
oc delete svc <name>                 # short names (svc, cm, ...) work too
oc delete all --all                  # everything in the namespace (careful!)
```

## Lessons learned

| Error | Cause | Fix |
| --- | --- | --- |
| `the server doesn't have a resource type "pod"` | `oc delete pod.yml` — filename treated as a type | `oc delete -f pod.yml` |
| `the server doesn't have a resource type "<name>"` | `oc delete <name>` with no type | `oc delete pod <name>` |
| `unknown shorthand flag: 'a' in -all` | Single dash on `--all` | `oc delete all --all` |
| `no name was specified` / `must have a single resource and name` | `oc delete all` with a comma list, no name/`--all` | `oc delete all --all`, or delete by file/type |
| `unknown flag: --image` | Create-only flag used on `delete` | `oc delete deployment mysql` |
| `AlreadyExists` on `oc create -f ...` | Resource already exists (created imperatively earlier) | `oc delete deployment mysql` first, or `oc apply -f ...` |
| MySQL pod stuck `Error`/`Pending` | Missing `MYSQL_*` env; no Secret yet | Create `mysql-secret` with the exact keys above, then the Deployment |
| `oc get pods -w` suspended | `Ctrl-Z` instead of `Ctrl-C` | Exit watch mode with `Ctrl-C` |
| Deleted pod reappears with a new suffix | Pod is owned by a Deployment | Delete the Deployment to remove the app |
| Hundreds of `Evicted` pods | Node pressure/eviction on the single CRC node; Deployment keeps replacing them | `oc describe node crc` / `oc describe pod <name>`, then `oc delete -f mysql-deployment.yml` clears the Deployment and all owned pods |
| Pod stuck in `ContainerCreating` | Container not started yet (pulling, or config/Secret problem) | `oc describe pod <name>`; check `oc get secret` has all 4 `MYSQL_*` keys |
| `bind: address already in use` on `crc start` (`docker.sock`) | Stale socket left by an interrupted start; `crc stop` does not remove it | Restart the daemon (`launchctl kickstart -k gui/$(id -u)/com.redhat.crc.daemon`), `rm ~/.crc/machines/crc/docker.sock`, then `crc start` |
| `oc` reports missing config though `~/.kube/config` exists | Empty `current-context` in `~/.kube/config` | Merge CRC's kubeconfig in (backup first): `KUBECONFIG=$HOME/.crc/machines/crc/kubeconfig:$HOME/.kube/config.bak oc config view --flatten > /tmp/merged && cp /tmp/merged ~/.kube/config`, leaving the `admin` (crc) context current |
| PV exists but no pod can use it / PVC stays `Pending` | A `PersistentVolume` alone is unusable; a matching `PersistentVolumeClaim` must bind it | Create the PVC with the same `storageClassName`, capacity, and access modes (see Persistent Volumes above) |
| All pods `Pending`, node tainted `disk-pressure` | CRC guest disk >~80% full (rotated apiserver audit logs are 200MB each) | Free space in the guest over SSH, e.g. `sudo bash -c 'rm -f /var/log/kube-apiserver/audit-*.log /var/log/openshift-apiserver/audit-*.log'` (quote the glob inside the sudo shell — an unprivileged shell cannot expand it in the root-only log dir), plus dangling-image prune; pressure clears once ~7GB+ is available on `/var` |
| `oc exec` fails: webhook `validate-exec.devworkspace-controller` has no endpoints | DevWorkspace webhook pods dead; the `validate-exec` webhook in `controller.devfile.io` points at a service with no endpoints | Remove just that webhook entry (backup first — see §10), or use a throwaway client pod: `oc run <name> --image=mysql --restart=Never -- mysql -h mysql-service …`, read `oc logs`, then delete the pod |
| `touch` in a mounted volume: `Permission denied` even as root/`777` | SELinux MCS labels: `hostPath` volumes are not relabeled for the pod's categories | Relabel the backing directory to the pod's context on the node (`sudo chcon -Rt svirt_sandbox_file_t … /var/lib/pv-nginx`, see §10) |
| Deployment apply fails on `spec.selector` / pod never starts | `selector:` placed at top level instead of under `spec:`, or `volumeMounts[].name` matches no `volumes[].name` | Put `selector.matchLabels` under `spec:` matching the template labels, and keep volume/mount names identical (see `nginx-deploy-secret.yml`) |

## Notes

- `oc get pod`, `oc get pods`, `oc get service`, `oc get services` — singular
  and plural type names both work.
- Pods created by a Deployment/Secret-consuming Deployment report `nodes` such
  as `crc` with `oc get pods -o wide`; standalone pods behave the same.
- Secret values in the session that produced these notes were local learning
  credentials only. Always use real secrets management outside a local cluster.
