# Kubernetes Lab 4 -- Deployment Strategies and Storage Troubleshooting

## Overview

In this lab, we deployed a logging application in the **staging
namespace** using Kubernetes. The goal was to test the behavior of
**emptyDir storage**, implement a **blue-green deployment strategy**,
and troubleshoot a configuration bug in a new application version.

------------------------------------------------------------------------

# Environment

-   Kubernetes Cluster: Minikube
-   Namespace: `staging`
-   Application: `logger`
-   Container Image: `busybox`

------------------------------------------------------------------------

# Part 1 -- Deploy Logger v1

We first created **logger version v1** using a Kubernetes Deployment.
This version writes timestamps continuously to a log file using an
`emptyDir` volume.

### Deployment File

`logger-v1.yaml`

Key configuration:

-   Container image: `busybox`
-   Log file path:

```{=html}
<!-- -->
```
    /log/output.txt

-   Volume type:

```{=html}
<!-- -->
```
    emptyDir

### Apply Deployment

    kubectl apply -f logger-v1.yaml

### Verify Pods

    kubectl get pods -n staging

------------------------------------------------------------------------

# Part 2 -- Test emptyDir Storage Behavior

We verified how `emptyDir` behaves during container and pod lifecycle
events.

### Check Log File

    kubectl exec -it -n staging <logger-v1-pod> -- sh
    cat /log/output.txt

Example output:

    Sat Mar 14 02:12:33 UTC 2026
    Sat Mar 14 02:12:43 UTC 2026

### Delete Pod

    kubectl delete pod -n staging <logger-v1-pod>

The Deployment recreated the pod automatically.

### Result

The previous log file was lost after pod recreation.

### Conclusion

`emptyDir` storage:

-   persists during container restarts
-   **is deleted when the pod is deleted**

------------------------------------------------------------------------

# Part 3 -- Create Logger Service

We created a **ClusterIP service** to expose the logger application.

### Service Manifest

`logger-service.yaml`

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: logger-service
  namespace: staging
spec:
  type: ClusterIP
  selector:
    version: v1
  ports:
  - port: 80
    targetPort: 80
```

### Apply Service

    kubectl apply -f logger-service.yaml

### Verify Service

    kubectl describe svc logger-service -n staging

------------------------------------------------------------------------

# Part 4 -- Deploy Logger v2 (Bug Version)

A new version of the logger application (`v2`) was deployed with a
configuration bug.

### Problem

The container attempted to write logs to:

    /log/output.txt

But the volume was mounted to:

    /var/log/app

This caused a path mismatch.

------------------------------------------------------------------------

# Part 5 -- Blue-Green Switch

We switched traffic from **v1** to **v2** by updating the service
selector.

    kubectl patch svc logger-service -n staging -p '{"spec":{"selector":{"version":"v2"}}}'

### Verify Service Routing

    kubectl describe svc logger-service -n staging

Example output:

    Selector: version=v2
    Endpoints: 10.244.0.124:80,10.244.0.123:80

------------------------------------------------------------------------

# Part 6 -- Troubleshooting

To diagnose the issue, we used:

    kubectl get pods -n staging
    kubectl describe pod -n staging <pod>
    kubectl logs -n staging <pod>

### Root Cause

Mismatch between:

Application log path:

    /log/output.txt

Volume mount path:

    /var/log/app

------------------------------------------------------------------------

# Part 7 -- Fix Logger v2

We corrected the volume mount path to match the application log
directory.

### Fixed Deployment

`logger-v2-fixed.yaml`

``` yaml
volumeMounts:
  - name: log-volume
    mountPath: /log
```

### Apply Fix

    kubectl apply -f logger-v2-fixed.yaml

### Monitor Rollout

    kubectl rollout status deployment/logger-v2 -n staging

------------------------------------------------------------------------

# Part 8 -- Verification

We verified that the logger application was writing logs successfully.

    kubectl exec -it -n staging <logger-v2-pod> -- sh
    cat /log/output.txt

Example output:

    Sat Mar 14 02:28:18 UTC 2026 - Host: logger-v2-c7dc49769-nvffp
    Sat Mar 14 02:28:28 UTC 2026 - Host: logger-v2-c7dc49769-nvffp

This confirms that the fix worked and the logger is writing logs
correctly.

------------------------------------------------------------------------

# Key Learnings

### emptyDir Storage

-   Lives as long as the **pod exists**
-   Deleted when the **pod is deleted**

### Blue-Green Deployment

Traffic can be switched between versions by updating **service
selectors**.

### Kubernetes Troubleshooting

Common debugging commands:

    kubectl get pods
    kubectl describe pod
    kubectl logs
    kubectl rollout status

------------------------------------------------------------------------

# Final Result

✔ Logger v1 deployed successfully\
✔ emptyDir storage behavior verified\
✔ Service created and configured\
✔ Logger v2 deployed and debugged\
✔ Blue-Green switch implemented\
✔ Volume mount bug fixed\
✔ Logging verified successfully

------------------------------------------------------------------------

# Commands Used

    kubectl apply -f logger-v1.yaml
    kubectl get pods -n staging
    kubectl exec -it -n staging <pod> -- sh
    kubectl delete pod -n staging <pod>

    kubectl apply -f logger-service.yaml
    kubectl describe svc logger-service -n staging

    kubectl apply -f logger-v2-bug.yaml
    kubectl get pods -n staging

    kubectl patch svc logger-service -n staging -p '{"spec":{"selector":{"version":"v2"}}}'

    kubectl apply -f logger-v2-fixed.yaml
    kubectl rollout status deployment/logger-v2 -n staging

    kubectl exec -it -n staging <logger-v2-pod> -- sh
    cat /log/output.txt

------------------------------------------------------------------------

✅ **Lab 4 completed successfully.**
