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
| `deployment-mysql.yml` | `Deployment/mysql` | MySQL Deployment (port 3306); env vars come from a Secret via `secretKeyRef` |
| `mysql-secret.yml` | `Secret/mysql-secret` | **Local only — gitignored, never commit.** See [MySQL Secret](#mysql-secret) |

## Prerequisites

A reachable OpenShift cluster and the `oc` CLI, logged in:

```sh
oc whoami            # confirm you are logged in
oc project           # show the current project/namespace
oc get pods          # baseline: whatever is already running
```

The commands below were run in the `default` namespace.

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
its `MYSQL_*` environment variables, which `deployment-mysql.yml` supplies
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
oc create -f deployment-mysql.yml
# Error from server (AlreadyExists): deployments.apps "mysql" already exists

oc delete deployment mysql
oc create -f deployment-mysql.yml
# deployment.apps/mysql created

oc get pods
# NAME                     READY   STATUS    RESTARTS   AGE
# mysql-7574bbf6ff-5tzh9   1/1     Running   0          5s
```

## 6. MySQL Secret

`deployment-mysql.yml` reads four values from Secret `mysql-secret`. The keys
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

## Cleanup cheatsheet

```sh
oc delete -f pod.yml                 # by file — safest while learning
oc delete -f service.yml
oc delete -f deployment.yml
oc delete -f deployment-mysql.yml
oc delete pod <name>                 # by type + name
oc delete deployment <name>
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

## Notes

- `oc get pod`, `oc get pods`, `oc get service`, `oc get services` — singular
  and plural type names both work.
- Pods created by a Deployment/Secret-consuming Deployment report `nodes` such
  as `crc` with `oc get pods -o wide`; standalone pods behave the same.
- Secret values in the session that produced these notes were local learning
  credentials only. Always use real secrets management outside a local cluster.
