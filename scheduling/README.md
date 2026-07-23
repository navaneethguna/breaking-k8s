Setup: Add a second node

minikube node add

Wait for it to finish, then verify:

kubectl get nodes

You should see minikube (control-plane) and minikube-m02 (worker).

---
Part 1: Node Selector

Concept: Schedule a pod onto a specific node by matching a label.

Step 1 — Label the worker node:
kubectl label node minikube-m02 env=prod

Step 2 — Verify the label:
kubectl get nodes --show-labels

Step 3 — Create a pod that uses nodeSelector:
# nodeselector-pod.yaml
kubectl apply -f nodeselector-pod.yaml
kubectl get pod nodeselector-demo -o wide   # should land on minikube-m02

Step 4 — See what happens without a matching label (create on a non-existent label):
# nodeselector-fail.yaml
kubectl apply -f nodeselector-fail.yaml
kubectl describe pod nodeselector-fail     # shows 0/2 nodes available
kubectl delete pod nodeselector-fail

---
Part 2: Taints and Tolerations

Concept: Taints repel pods from nodes. Tolerations let pods opt in despite the taint.

Taint effects:

┌──────────────────┬─────────────────────────────────────────────────────┐
│      Effect      │                      Behavior                       │
├──────────────────┼─────────────────────────────────────────────────────┤
│ NoSchedule       │ New pods won't be scheduled unless they tolerate it │
├──────────────────┼─────────────────────────────────────────────────────┤
│ PreferNoSchedule │ Kubernetes tries to avoid it but may still schedule │
├──────────────────┼─────────────────────────────────────────────────────┤
│ NoExecute        │ Evicts running pods that don't tolerate it          │
└──────────────────┴─────────────────────────────────────────────────────┘

Step 1 — Taint the worker node:
kubectl taint node minikube-m02 env=prod:NoSchedule

Step 2 — Create a pod WITHOUT toleration (should go to minikube, not m02):
# no-toleration.yaml
kubectl apply -f no-toleration.yaml
kubectl get pod no-toleration -o wide    # lands on minikube (control-plane)

Step 3 — Create a pod WITH toleration (can land on either node):
# with-toleration.yaml
kubectl apply -f with-toleration.yaml
kubectl get pod with-toleration -o wide

Step 4 — Combine taint + nodeSelector (force pod ONLY to the tainted node):
# targeted.yaml
kubectl apply -f targeted.yaml
kubectl get pod targeted-pod -o wide    # must land on minikube-m02

Step 5 — Test NoExecute (eviction):
# Add NoExecute taint
kubectl taint node minikube-m02 env=prod:NoExecute

# Watch no-toleration pod — it will be evicted
kubectl get pods -o wide -w

Cleanup:
kubectl taint node minikube-m02 env=prod:NoSchedule- env=prod:NoExecute-
kubectl delete pod nodeselector-demo no-toleration with-toleration targeted-pod
kubectl label node minikube-m02 env-

*Happy Learning*