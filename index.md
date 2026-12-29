---
layout: default
title: "Connect Argo CD to your Kubernetes cluster and GitHub"
description: "A beginner's guide to GitOps: install Argo CD, link it to a private GitHub repository, deploy an app, change it from GitHub and test self-heal."
---

## Introduction

In my lab, this is my first time connecting **Argo CD** to my **Kubernetes cluster**. I want to show every step, from an empty cluster to an app that updates by itself.

Without Argo CD, I must connect to the cluster and type commands each time I want to change something. After some weeks, nobody knows who changed what, or which version is the right one.

With Argo CD, I write what I want in a YAML file and I keep this file in **GitHub**. Argo CD runs inside my cluster. It reads GitHub, pulls the configuration, and makes the cluster look the same as the file. This way of working is called **GitOps**: GitHub is the only place where I make changes.

In this lab, I will:

- Install Argo CD in my Kubernetes cluster.
- Link it to my private GitHub repository, with a read-only key.
- Start a first app, nginx, from a YAML file in GitHub.
- Change the number of pods and the version from GitHub, and watch the cluster follow.
- Add a second app, the 2048 game, and put nginx in front of it.
- Test **self-heal**: I delete the app by hand, and Argo CD brings it back by itself.

I do all the changes in the web browser, on GitHub. I do not need Visual Studio Code or any other editor.

## The architecture

<figure class="shot"><a href="images/01-architecture-github-on-the-left-the-kubernet.webp"><img src="images/01-architecture-github-on-the-left-the-kubernet.webp" width="2200" height="1247" alt="Architecture: GitHub on the left, the Kubernetes cluster on the right, with Argo CD inside pulling the YAML from GitHub and applying it"></a><figcaption>Architecture: GitHub on the left, the Kubernetes cluster on the right, with Argo CD inside pulling the YAML from GitHub and applying it</figcaption></figure>

1. I change a YAML file and merge it.
2. Argo CD pulls the change from GitHub.
3. Argo CD applies it in the cluster.
4. If someone changes the cluster by hand, Argo CD repairs it.

GitHub never connects to the cluster: **Argo CD always starts the connection**.

## Words to know

| **Word** | **In simple words** |
|---|---|
| Cluster | A group of machines that run your apps together. |
| Pod | A small box where one copy of your app runs. |
| Deployment | The order: “always keep 3 copies of this app running”. |
| Service | A fixed address in front of the pods. |
| Namespace | A folder that keeps one project apart from the others. |
| YAML | A text file that describes what you want. |
| Repository (repo) | A project folder on GitHub. |
| Branch | A copy of your files where you can prepare a change safely. |
| Pull request | A page that shows your change before you accept it. |
| Merge | Accept the change and put it in the main branch. |
| Argo CD | A program in your cluster. It reads GitHub and applies what it finds. |
| Synced / Healthy | Synced: the cluster is the same as GitHub. Healthy: the app is running well. |

## What you need

- A Kubernetes cluster that is already running, and a terminal where `kubectl` works.
- A GitHub account and one repository. In this example it is private and called `k8s-lab`.

## The path

| **Part** | **What you do** | **Where** |
|---|---|---|
| 1 | Check your cluster | Terminal |
| 2 | Install Argo CD | Terminal |
| 3 | Install the argocd tool | Terminal |
| 4 | Put your first app in GitHub | GitHub |
| 5 | Link GitHub to Argo CD | GitHub, then terminal |
| 6 | Start the app with Argo CD | Terminal, then browser |
| 7 | Change the app from GitHub | GitHub |
| 8 | Check that the change arrived | Terminal |
| 9 | Add a second app: the 2048 game | GitHub, then terminal |
| 10 | Put nginx in front of the game | GitHub, then browser |
| 11 | Test self-heal, undo and finish | Terminal, then GitHub |

**Before you start:** in every command, replace `demo-user` with your GitHub username and `k8s-lab` with your repo name. The commit numbers (such as `645b151`) will be different for you. In the GitHub screenshots they are replaced with `a1b2c3d`. In the pictures, the numbers in the red labels show the order of the clicks. The terminal pictures are redrawn from the real lab output so that they are easy to read. Some of them show only the useful lines.
{: .call .note}

## Part 1. Check your cluster

<span class="st">Step 1.1</span> Open your terminal and list the machines of your cluster.
{: .step}

```bash
kubectl get nodes
```

<span class="st">Step 1.2</span> Check that your cluster can reach GitHub.
{: .step}

```bash
curl -sL -o /dev/null -w '%{http_code}\n' https://github.com
```

**You should see:** every machine is `Ready`, and GitHub answers `200`.
{: .see}

<figure class="shot"><a href="images/02-nodes-are-ready-and-github-answers-200.webp"><img src="images/02-nodes-are-ready-and-github-answers-200.webp" width="1839" height="316" alt="Nodes are Ready and GitHub answers 200" loading="lazy"></a><figcaption>Nodes are Ready and GitHub answers 200</figcaption></figure>

## Part 2. Install Argo CD

<span class="st">Step 2.1</span> Create a separate space (a namespace) for Argo CD.
{: .step}

```bash
kubectl create namespace argocd
```

<figure class="shot"><a href="images/03-namespace-argocd-created.webp"><img src="images/03-namespace-argocd-created.webp" width="1321" height="140" alt="Namespace argocd created" loading="lazy"></a><figcaption>Namespace argocd created</figcaption></figure>

<span class="st">Step 2.2</span> Install Argo CD with its official file. You do not change anything in this file. The address contains the version, here `v3.6.7`.
{: .step}

```bash
kubectl apply -n argocd --server-side -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

| **Piece of the command** | **Meaning** |
|---|---|
| `apply` | Create what is written in the file. |
| `-n argocd` | Put it in the argocd namespace. |
| `--server-side` | Needed because this file is very big. |
| `-f https://…` | The address of the file. |

**You should see:** a long list that ends with `serverside-applied`.
{: .see}

<figure class="shot"><a href="images/04-argo-cd-objects-created.webp"><img src="images/04-argo-cd-objects-created.webp" width="1574" height="360" alt="Argo CD objects created" loading="lazy"></a><figcaption>Argo CD objects created</figcaption></figure>

<span class="st">Step 2.3</span> Wait about one minute, then check that Argo CD is running.
{: .step}

```bash
kubectl get pods -n argocd
```

**You should see:** 7 pods, all `1/1` and `Running`.
{: .see}

<figure class="shot"><a href="images/05-seven-argo-cd-pods-running.webp"><img src="images/05-seven-argo-cd-pods-running.webp" width="1603" height="486" alt="Seven Argo CD pods running" loading="lazy"></a><figcaption>Seven Argo CD pods running</figcaption></figure>

## Part 3. Install the argocd tool

`argocd` is a small command. You use it to talk to Argo CD from your terminal.

<span class="st">Step 3.1</span> Download the tool, install it, then check its version. Use the same version as your Argo CD (here `v3.6.7`).
{: .step}

```bash
curl -fsSL -o argocd \
  https://github.com/argoproj/argo-cd/releases/download/v3.6.7/argocd-linux-amd64
install -m 755 argocd /usr/local/bin/argocd
argocd version --client --short
```

<figure class="shot"><a href="images/06-argocd-tool-installed-version-3-6-7.webp"><img src="images/06-argocd-tool-installed-version-3-6-7.webp" width="935" height="140" alt="argocd tool installed, version 3.6.7" loading="lazy"></a><figcaption>argocd tool installed, version 3.6.7</figcaption></figure>

<span class="st">Step 3.2</span> Tell your terminal to work in the argocd namespace. The next `argocd` commands need it.
{: .step}

```bash
kubectl config set-context --current --namespace=argocd
```

## Part 4. Put your first app in GitHub

The first app is nginx, a small web server. You only describe it in a file. Nothing starts yet.

<span class="st">Step 4.1</span> Open your repo on GitHub. Click **Add file**, then **Create new file**.
{: .step}

<figure class="shot"><a href="images/07-repository-page-with-add-file-marked.webp"><img src="images/07-repository-page-with-add-file-marked.webp" width="2200" height="761" alt="Repository page with Add file marked" loading="lazy"></a><figcaption>Repository page with Add file marked</figcaption></figure>

<span class="st">Step 4.2</span> In the name box, type `demo-web/web.yaml`. The `/` creates the folder. Paste the text below in the big box, then click **Commit changes**.
{: .step}

<figure class="shot"><a href="images/08-new-file-with-the-name-and-commit-changes-ma.webp"><img src="images/08-new-file-with-the-name-and-commit-changes-ma.webp" width="2200" height="619" alt="New file with the name and Commit changes marked" loading="lazy"></a><figcaption>New file with the name and Commit changes marked</figcaption></figure>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: web
  name: web
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - image: nginx:1.27
        name: nginx
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: web
  name: web
  namespace: demo
spec:
  ports:
  - name: 80-80
    nodePort: 30143
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: web
  type: NodePort
```

Keep the spaces at the start of each line. In YAML, they are important.
{: .call .note}

| **Line in the file** | **Meaning** |
|---|---|
| `replicas: 2` | Run 2 copies (2 pods). |
| `image: nginx:1.27` | The app and its version. |
| `namespace: demo` | The folder in the cluster where it runs. |
| `app: web` | A label. The Service uses it to find the pods. |
| `nodePort: 30143` | The door to open the app from your browser. |

<span class="st">Step 4.3</span> Keep **Commit directly to the main branch**, then click **Commit changes**. You do this only for the first file.
{: .step}

<figure class="shot narrow"><a href="images/09-commit-window-with-main-selected.webp"><img src="images/09-commit-window-with-main-selected.webp" width="2100" height="1575" alt="Commit window with main selected" loading="lazy"></a><figcaption>Commit window with main selected</figcaption></figure>

<span class="st">Step 4.4</span> Check that your file is there.
{: .step}

<figure class="shot"><a href="images/10-web-yaml-in-the-demo-web-folder.webp"><img src="images/10-web-yaml-in-the-demo-web-folder.webp" width="2130" height="795" alt="web.yaml in the demo-web folder" loading="lazy"></a><figcaption>web.yaml in the demo-web folder</figcaption></figure>

## Part 5. Link GitHub to Argo CD

Your repo is private, so Argo CD needs a key to read it. On GitHub, this key is called a **token**.

<span class="st">Step 5.1</span> On GitHub, click your profile picture, then **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens** > **Generate new token**.
{: .step}

<span class="st">Step 5.2</span> Fill in the form like this, then click **Generate token** and copy the token.
{: .step}

| **Field** | **Choose** |
|---|---|
| Token name | `argocd-k8s-lab` |
| Expiration | A short time, for example 7 days |
| Repository access | Only select repositories, then `k8s-lab` |
| Permissions | Contents: Read-only |

**A token is like a password.** Never put it in a file, a chat or a screenshot. If someone sees it, delete it and create a new one.
{: .call .warn}

<span class="st">Step 5.3</span> In the terminal, link the repo.
{: .step}

```bash
argocd repo add https://github.com/demo-user/k8s-lab.git --username demo-user --core
```

| **Piece of the command** | **Meaning** |
|---|---|
| `repo add` | Add a repo to Argo CD. |
| `https://…k8s-lab.git` | The address of your repo. |
| `--username` | Your GitHub username, not your email. |
| `--core` | Use the access you already have to the cluster. |

<span class="st">Step 5.4</span> At `Password:`, paste your **token** and press Enter. Nothing shows on the screen while you paste. This is normal.
{: .step}

<figure class="shot"><a href="images/11-token-asked-then-repo-added.webp"><img src="images/11-token-asked-then-repo-added.webp" width="1892" height="184" alt="Token asked, then repo added" loading="lazy"></a><figcaption>Token asked, then repo added</figcaption></figure>

<span class="st">Step 5.5</span> Check the link.
{: .step}

```bash
argocd repo list --core
```

**You should see:** your repo, with the status `Successful`.
{: .see}

<figure class="shot"><a href="images/12-repo-list-with-status-successful.webp"><img src="images/12-repo-list-with-status-successful.webp" width="2109" height="222" alt="Repo list with status Successful" loading="lazy"></a><figcaption>Repo list with status Successful</figcaption></figure>

## Part 6. Start the app with Argo CD

Now Argo CD can read your repo. You must still tell it which folder to follow, and where to run it. You do this only once.

<span class="st">Step 6.1</span> Create the namespace for your app.
{: .step}

```bash
kubectl create namespace demo
```

<span class="st">Step 6.2</span> Tell Argo CD to follow the folder `demo-web`.
{: .step}

```bash
argocd app create web --core \
  --repo https://github.com/demo-user/k8s-lab.git --path demo-web \
  --dest-server https://kubernetes.default.svc --dest-namespace demo \
  --sync-policy automated --self-heal
```

<figure class="shot"><a href="images/13-the-create-command-with-each-part-explained.webp"><img src="images/13-the-create-command-with-each-part-explained.webp" width="1844" height="272" alt="The create command with each part explained" loading="lazy"></a><figcaption>The create command with each part explained</figcaption></figure>

| **Piece of the command** | **Meaning** |
|---|---|
| `--repo` and `--path` | FROM: your repo, folder demo-web. |
| `--dest-server` | TO: this same cluster. This address exists in every cluster. |
| `--dest-namespace demo` | TO: the demo namespace. |
| `--sync-policy automated` | Update by itself when GitHub changes. |
| `--self-heal` | Repair by itself if someone changes the cluster by hand. |

<span class="st">Step 6.3</span> Check the app.
{: .step}

```bash
argocd app get web --core
```

**You should see:** `Synced` and `Healthy`. If not, wait 30 seconds and run the command again.
{: .see}

<figure class="shot"><a href="images/14-app-created-synced-and-healthy.webp"><img src="images/14-app-created-synced-and-healthy.webp" width="1298" height="668" alt="App created, Synced and Healthy" loading="lazy"></a><figcaption>App created, Synced and Healthy</figcaption></figure>

<span class="st">Step 6.4</span> Open the app in your browser at `http://NODE-IP:30143`. Replace `NODE-IP` with the address of one of your machines. In a KodeKloud lab, click the three dots, then **View Port**, and type `30143`.
{: .step}

<figure class="shot"><a href="images/15-welcome-to-nginx-page.webp"><img src="images/15-welcome-to-nginx-page.webp" width="2200" height="733" alt="Welcome to nginx page" loading="lazy"></a><figcaption>Welcome to nginx page</figcaption></figure>

## Part 7. Change the app from GitHub

This is what you will do every day: **edit, branch, pull request, merge**. In this example, you go from 2 pods to 3.

<span class="st">Step 7.1</span> In GitHub, open `demo-web/web.yaml` and click the pencil.
{: .step}

<figure class="shot"><a href="images/16-pencil-replicas-and-image-marked.webp"><img src="images/16-pencil-replicas-and-image-marked.webp" width="2200" height="875" alt="Pencil, replicas and image marked" loading="lazy"></a><figcaption>Pencil, replicas and image marked</figcaption></figure>

<span class="st">Step 7.2</span> Change `replicas: 2` to `replicas: 3`, then click **Commit changes**.
{: .step}

<figure class="shot"><a href="images/17-replicas-changed-to-3.webp"><img src="images/17-replicas-changed-to-3.webp" width="2200" height="885" alt="replicas changed to 3" loading="lazy"></a><figcaption>replicas changed to 3</figcaption></figure>

<span class="st">Step 7.3</span> Choose **Create a new branch**. Give it a clear name, such as `replicas-3`, then click **Propose changes**.
{: .step}

<figure class="shot narrow"><a href="images/18-new-branch-selected-in-the-window.webp"><img src="images/18-new-branch-selected-in-the-window.webp" width="2200" height="1635" alt="New branch selected in the window" loading="lazy"></a><figcaption>New branch selected in the window</figcaption></figure>

<span class="st">Step 7.4</span> Check that **base** is `main` and **compare** is your branch. Click **Create pull request**.
{: .step}

<figure class="shot"><a href="images/19-create-pull-request.webp"><img src="images/19-create-pull-request.webp" width="2200" height="434" alt="Create pull request" loading="lazy"></a><figcaption>Create pull request</figcaption></figure>

<span class="st">Step 7.5</span> Look at your change. Red is the old line, green is the new line.
{: .step}

<figure class="shot"><a href="images/20-old-value-in-red-new-value-in-green.webp"><img src="images/20-old-value-in-red-new-value-in-green.webp" width="2100" height="840" alt="Old value in red, new value in green" loading="lazy"></a><figcaption>Old value in red, new value in green</figcaption></figure>

<span class="st">Step 7.6</span> Click **Merge pull request**.
{: .step}

<figure class="shot"><a href="images/21-merge-pull-request-button.webp"><img src="images/21-merge-pull-request-button.webp" width="2100" height="570" alt="Merge pull request button" loading="lazy"></a><figcaption>Merge pull request button</figcaption></figure>

<span class="st">Step 7.7</span> Click **Confirm merge**. This picture comes from another change (6 to 3), but you click in the same place.
{: .step}

<figure class="shot"><a href="images/22-confirm-merge-button.webp"><img src="images/22-confirm-merge-button.webp" width="2200" height="1015" alt="Confirm merge button" loading="lazy"></a><figcaption>Confirm merge button</figcaption></figure>

**You should see:** the purple **Merged** message. Your change is now in `main`.
{: .see}

<figure class="shot"><a href="images/23-pull-request-merged.webp"><img src="images/23-pull-request-merged.webp" width="2200" height="496" alt="Pull request merged" loading="lazy"></a><figcaption>Pull request merged</figcaption></figure>

**Remember:** Argo CD follows only the `main` branch. Nothing changes in the cluster before the merge.
{: .call .key}

## Part 8. Check that the change arrived

Argo CD looks at GitHub about every 3 minutes. With `--refresh`, it looks right now.

<span class="st">Step 8.1</span> Ask Argo CD to look at GitHub now.
{: .step}

```bash
argocd app get web --core --refresh | grep Status:
```

<span class="st">Step 8.2</span> See the list of changes it received.
{: .step}

```bash
argocd app history web --core
```

<figure class="shot"><a href="images/24-new-commit-found-and-new-line-in-the-history.webp"><img src="images/24-new-commit-found-and-new-line-in-the-history.webp" width="1405" height="448" alt="New commit found and new line in the history" loading="lazy"></a><figcaption>New commit found and new line in the history</figcaption></figure>

<span class="st">Step 8.3</span> See the result in the cluster.
{: .step}

```bash
kubectl get pods -n demo
```

**You should see:** 3 pods.
{: .see}

<figure class="shot"><a href="images/25-new-commit-received-and-third-pod-created.webp"><img src="images/25-new-commit-received-and-third-pod-created.webp" width="1436" height="448" alt="New commit received and third pod created" loading="lazy"></a><figcaption>New commit received and third pod created</figcaption></figure>

| **Word** | **Meaning** |
|---|---|
| `OutOfSync` | GitHub has something new. Argo CD is about to apply it. |
| `Synced` | The cluster is the same as GitHub. |
| `Healthy` | The app is running well. |
| `645b151` | The commit number. It is the same in GitHub and in Argo CD. |

### Example: change the nginx version

Do Part 7 again. This time, change `replicas` to `6` and `image` to `nginx:1.30`. Kubernetes makes new pods, because a running pod cannot change its version.

```bash
kubectl get deployment web -n demo -o wide
```

<figure class="shot"><a href="images/26-six-new-pods-with-nginx-1-30.webp"><img src="images/26-six-new-pods-with-nginx-1-30.webp" width="1513" height="618" alt="Six new pods with nginx 1.30" loading="lazy"></a><figcaption>Six new pods with nginx 1.30</figcaption></figure>

### Example: use fewer pods

Do Part 7 again and change `replicas` to `3`. Kubernetes removes 3 pods and keeps the others.

<figure class="shot"><a href="images/27-three-pods-left.webp"><img src="images/27-three-pods-left.webp" width="1640" height="272" alt="Three pods left" loading="lazy"></a><figcaption>Three pods left</figcaption></figure>

### See what was in each version

```bash
argocd app history web --core
```

<figure class="shot"><a href="images/28-history-of-changes.webp"><img src="images/28-history-of-changes.webp" width="1403" height="360" alt="History of changes" loading="lazy"></a><figcaption>History of changes</figcaption></figure>

Take a commit number from the history and use it in this command.

```bash
argocd app manifests web --core --revision 645b151 | grep -E 'replicas|image:'
```

<figure class="shot"><a href="images/29-content-of-two-versions.webp"><img src="images/29-content-of-two-versions.webp" width="1783" height="360" alt="Content of two versions" loading="lazy"></a><figcaption>Content of two versions</figcaption></figure>

## Part 9. Add a second app: the 2048 game

To add an app, add a file in the same folder. Argo CD finds it by itself. You do not need a new command.

<span class="st">Step 9.1</span> In GitHub, open the folder `demo-web`. Click **Add file**, then **Create new file**.
{: .step}

<figure class="shot"><a href="images/30-add-file-in-the-demo-web-folder.webp"><img src="images/30-add-file-in-the-demo-web-folder.webp" width="2200" height="561" alt="Add file in the demo-web folder" loading="lazy"></a><figcaption>Add file in the demo-web folder</figcaption></figure>

<span class="st">Step 9.2</span> Name the file `game-2048.yaml` and paste the text below.
{: .step}

<figure class="shot"><a href="images/31-name-field-and-editor-marked.webp"><img src="images/31-name-field-and-editor-marked.webp" width="1980" height="585" alt="Name field and editor marked" loading="lazy"></a><figcaption>Name field and editor marked</figcaption></figure>

```yaml
# Source: https://github.com/kubernetes-sigs/aws-load-balancer-controller/blob/main/docs/examples/2048/2048_full.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: demo
  name: deployment-2048
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: app-2048
  replicas: 1
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app-2048
    spec:
      containers:
      - image: jonstacks/docker-2048:latest
        imagePullPolicy: Always
        name: app-2048
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  namespace: demo
  name: service-2048
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
  type: ClusterIP
  selector:
    app.kubernetes.io/name: app-2048
```

| **Line in the file** | **Meaning** |
|---|---|
| `replicas: 1` | One pod is enough. |
| `image: jonstacks/docker-2048:latest` | The game. It is a public image from one person, so use it only in a lab. |
| `name: service-2048` | The name nginx will use in Part 10. |
| `type: ClusterIP` | Open only inside the cluster. |

<span class="st">Step 9.3</span> Click **Commit changes**. Choose **Create a new branch**, name it `add-2048`, and click **Propose changes**.
{: .step}

<figure class="shot narrow"><a href="images/32-branch-add-2048.webp"><img src="images/32-branch-add-2048.webp" width="2200" height="1635" alt="Branch add-2048" loading="lazy"></a><figcaption>Branch add-2048</figcaption></figure>

<span class="st">Step 9.4</span> Click **Create pull request**.
{: .step}

<figure class="shot"><a href="images/33-create-pull-request-for-the-game.webp"><img src="images/33-create-pull-request-for-the-game.webp" width="2200" height="548" alt="Create pull request for the game" loading="lazy"></a><figcaption>Create pull request for the game</figcaption></figure>

<span class="st">Step 9.5</span> Click **Merge pull request**, then **Confirm merge**.
{: .step}

<figure class="shot"><a href="images/34-merge-the-game.webp"><img src="images/34-merge-the-game.webp" width="2100" height="570" alt="Merge the game" loading="lazy"></a><figcaption>Merge the game</figcaption></figure>

<span class="st">Step 9.6</span> Check that the game is running.
{: .step}

```bash
argocd app get web --core --refresh
kubectl get deployments -n demo
```

**You should see:** `deployment-2048` with `1/1`.
{: .see}

## Part 10. Put nginx in front of the game

For now, the game is closed from outside. You will use nginx as the front door: the visitor opens nginx on port `30143`, and nginx shows the game. It is the blue path at the bottom of the architecture.

You need two changes: a new settings file, and a few lines in `web.yaml`. Put both in the **same branch**, so they arrive together.

<span class="st">Step 10.1</span> In `demo-web`, create the file `web-config.yaml` with this text.
{: .step}

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: demo
data:
  default.conf: |
    server {
        listen 80;
        location / {
            proxy_pass http://service-2048;
        }
    }
```

<figure class="shot"><a href="images/35-web-config-yaml-with-the-important-lines-mar.webp"><img src="images/35-web-config-yaml-with-the-important-lines-mar.webp" width="2200" height="733" alt="web-config.yaml with the important lines marked" loading="lazy"></a><figcaption>web-config.yaml with the important lines marked</figcaption></figure>

<span class="st">Step 10.2</span> Click **Commit changes**, choose **Create a new branch**, and name it `link-nginx-2048`. **Do not create the pull request yet.**
{: .step}

<span class="st">Step 10.3</span> At the top left, change the branch from `main` to `link-nginx-2048`. Open `web.yaml`, click the pencil, and add these 7 lines just after `name: nginx`.
{: .step}

```yaml
        volumeMounts:
        - name: config
          mountPath: /etc/nginx/conf.d
      volumes:
      - name: config
        configMap:
          name: web-config
```

<figure class="shot"><a href="images/36-the-lines-to-add-in-web-yaml.webp"><img src="images/36-the-lines-to-add-in-web-yaml.webp" width="2200" height="942" alt="The lines to add in web.yaml" loading="lazy"></a><figcaption>The lines to add in web.yaml</figcaption></figure>

| **Block** | **Meaning** |
|---|---|
| `ConfigMap` | A small settings file kept in the cluster. |
| `volumes` | Takes this settings file. |
| `volumeMounts` | Puts it in the nginx folder, so nginx can read it. |
| `proxy_pass` | Sends the visitors to the game. |

<span class="st">Step 10.4</span> Click **Commit changes** and keep the same branch, `link-nginx-2048`.
{: .step}

<figure class="shot narrow"><a href="images/37-commit-to-the-same-branch.webp"><img src="images/37-commit-to-the-same-branch.webp" width="2100" height="1575" alt="Commit to the same branch" loading="lazy"></a><figcaption>Commit to the same branch</figcaption></figure>

<span class="st">Step 10.5</span> Open the **Pull requests** tab and create the pull request. In **Files changed**, check that you see both files.
{: .step}

<figure class="shot"><a href="images/38-both-files-in-the-pull-request.webp"><img src="images/38-both-files-in-the-pull-request.webp" width="2200" height="1234" alt="Both files in the pull request" loading="lazy"></a><figcaption>Both files in the pull request</figcaption></figure>

<span class="st">Step 10.6</span> Click **Merge pull request**, then **Confirm merge**.
{: .step}

<figure class="shot"><a href="images/39-merged-with-the-commit-number-marked.webp"><img src="images/39-merged-with-the-commit-number-marked.webp" width="2200" height="724" alt="Merged, with the commit number marked" loading="lazy"></a><figcaption>Merged, with the commit number marked</figcaption></figure>

<span class="st">Step 10.7</span> Check that nginx now shows the game.
{: .step}

```bash
argocd app get web --core --refresh | grep Status:
curl -s http://localhost:30143 | grep '<title>'
curl -sI http://localhost:30143 | grep -i server
```

Run these commands on a machine of the cluster. From another computer, replace `localhost` with `NODE-IP`.

**You should see:** the title `2048`, and your nginx version.
{: .see}

<figure class="shot"><a href="images/40-port-30143-shows-the-game-through-nginx.webp"><img src="images/40-port-30143-shows-the-game-through-nginx.webp" width="1329" height="448" alt="Port 30143 shows the game through nginx" loading="lazy"></a><figcaption>Port 30143 shows the game through nginx</figcaption></figure>

<span class="st">Step 10.8</span> Open port `30143` in your browser again. You see the game. Play with the arrow keys of your keyboard.
{: .step}

<figure class="shot narrow"><a href="images/41-2048-game-in-the-browser.webp"><img src="images/41-2048-game-in-the-browser.webp" width="2200" height="1986" alt="2048 game in the browser" loading="lazy"></a><figcaption>2048 game in the browser</figcaption></figure>

## Part 11. Test self-heal, undo and finish

### Check everything

<span class="st">Step 11.1</span> Run these 4 checks. Use them each time you want to know if your app works.
{: .step}

```bash
kubectl get deployments -n demo -o wide
```

<figure class="shot"><a href="images/42-deployments-ready.webp"><img src="images/42-deployments-ready.webp" width="2200" height="235" alt="Deployments ready" loading="lazy"></a><figcaption>Deployments ready</figcaption></figure>

```bash
kubectl get svc -n demo
curl -s http://localhost:30143 | grep '<title>'
kubectl exec deployment/web -n demo -- nginx -v
```

<figure class="shot"><a href="images/43-four-checks-of-the-app.webp"><img src="images/43-four-checks-of-the-app.webp" width="1703" height="492" alt="Four checks of the app" loading="lazy"></a><figcaption>Four checks of the app</figcaption></figure>

<span class="st">Step 11.2</span> See everything that Argo CD manages.
{: .step}

```bash
argocd app get web --core
```

<figure class="shot"><a href="images/44-full-argo-cd-status.webp"><img src="images/44-full-argo-cd-status.webp" width="1636" height="668" alt="Full Argo CD status" loading="lazy"></a><figcaption>Full Argo CD status</figcaption></figure>

```bash
argocd app history web --core
```

<figure class="shot"><a href="images/45-full-argo-cd-status-and-history.webp"><img src="images/45-full-argo-cd-status-and-history.webp" width="1514" height="492" alt="Full Argo CD status and history" loading="lazy"></a><figcaption>Full Argo CD status and history</figcaption></figure>

### Test self-heal

Self-heal means: if someone changes the cluster by hand, Argo CD puts it back as in GitHub. Do this test only in a lab, because the app stops for a few seconds.

<span class="st">Step 11.3</span> Delete nginx by hand, wait 15 seconds, then look at the pods.
{: .step}

```bash
kubectl delete deployment web -n demo
kubectl get pods -n demo -l app=web
```

**You should see:** 3 new pods. You did not create them, Argo CD did.
{: .see}

<figure class="shot"><a href="images/46-nginx-deleted-then-brought-back-by-argo-cd.webp"><img src="images/46-nginx-deleted-then-brought-back-by-argo-cd.webp" width="1615" height="668" alt="nginx deleted, then brought back by Argo CD" loading="lazy"></a><figcaption>nginx deleted, then brought back by Argo CD</figcaption></figure>

### Undo a change

<span class="st">Step 11.4</span> In GitHub, open the pull request that you merged and click **Revert**. Then create and merge the new pull request. Argo CD puts the old version back.
{: .step}

If the change you undo had **added** a file, such as `game-2048.yaml`, Argo CD does not delete the app from the cluster by itself. This is a safety: automatic delete (`--auto-prune`) is off by default.
{: .call .note}

<figure class="shot"><a href="images/23-pull-request-merged.webp"><img src="images/23-pull-request-merged.webp" width="2200" height="496" alt="Revert button on a merged pull request" loading="lazy"></a><figcaption>Revert button on a merged pull request</figcaption></figure>

### Finish

<span class="st">Step 11.5</span> When you no longer need the lab, delete the token on GitHub: **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens**.
{: .step}

## Extra: open the Argo CD web page (lab only)

This part is optional. The web page shows your apps as a map.

**Lab only.** These commands turn off encryption (HTTPS) between Argo CD and the page that opens it. Do not do this in production.
{: .call .warn}

```bash
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"NodePort"}}'
kubectl patch configmap argocd-cmd-params-cm -n argocd --type merge \
  -p '{"data":{"server.insecure":"true"}}'
kubectl rollout restart deployment argocd-server -n argocd
kubectl get svc argocd-server -n argocd
```

In the last result, look at `PORT(S)`. The number after `80:` is the port to open in your browser.

The username is `admin`. This command shows the password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

<figure class="shot"><a href="images/47-argo-cd-login-page.webp"><img src="images/47-argo-cd-login-page.webp" width="2200" height="1019" alt="Argo CD login page" loading="lazy"></a><figcaption>Argo CD login page</figcaption></figure>

## Memo: every day on one page

| **I want to…** | **I do this** |
|---|---|
| Change the number of pods | Edit `replicas` in GitHub, then merge |
| Change the version | Edit `image` in GitHub, then merge |
| Add an app | Add a YAML file in `demo-web`, then merge |
| Undo a change | **Revert** on the pull request, then merge |

| **I want to know…** | **I type this** |
|---|---|
| Did my change arrive? | `argocd app get web --core --refresh` |
| Which changes arrived? | `argocd app history web --core` |
| Are my pods running? | `kubectl get pods -n demo` |
| Which port do I open? | `kubectl get svc -n demo` |
| Which version is running? | `kubectl get deployment web -n demo -o wide` |
| Is GitHub linked? | `argocd repo list --core` |

**The golden rule:** change files in GitHub, not the cluster. With self-heal, Argo CD puts back what you change by hand.
{: .call .key}
