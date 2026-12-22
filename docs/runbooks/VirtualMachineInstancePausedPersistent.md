# VirtualMachineInstancePausedPersistent

## Meaning

This alert fires when a virtual machine (VM) has been in the `Paused` state
for more than 5 minutes.

A VM can be paused for several reasons:

- **IO error:** The guest was paused automatically because of a persistent
  storage I/O error (e.g. a disconnected RWX volume or a failed backing store).
- **User pause:** An administrator intentionally paused the VM via
  `virtctl pause`.
- **Migration monitor:** KubeVirt paused the guest as part of a live migration.

The underlying metric (`kubevirt_vm_info{status="paused"}`) does not expose
the pause reason directly. Follow the diagnosis steps below to identify the
cause before taking action.

## Impact

- **Severity:** Critical
- **User impact:** The VM is frozen; guest workloads are halted and
  unresponsive.
- **Business impact:** Applications running inside the VM are unavailable for
  the duration of the pause.

## Diagnosis

1. Identify the paused VM:

   ```bash
   $ export NAMESPACE="$(kubectl get kubevirt -A \
       -o custom-columns="":.metadata.namespace)"
   $ kubectl get vms -A -o wide | grep -i paused
   ```

2. Check the VMI conditions to find the pause reason:

   ```bash
   $ kubectl get vmi <vmi-name> -n <vm-namespace> -o yaml
   ```

   Look for a condition of type `Paused` in `status.conditions`. The `reason`
   and `message` fields indicate why the VM was paused. Common values:

   | `reason`                   | Cause                               |
   |----------------------------|-------------------------------------|
   | `PausedIOError`            | Storage I/O error (most critical)   |
   | `PausedByUser`             | Manually paused via `virtctl pause` |
   | `PausedByMigrationMonitor` | Paused during live migration        |

3. If the reason is `PausedIOError`, investigate the storage layer:

   ```bash
   # Check PVC status
   $ kubectl get pvc -n <vm-namespace>
   $ kubectl describe pvc <pvc-name> -n <vm-namespace>

   # Check storage-related events
   $ kubectl get events -n <vm-namespace> \
     --sort-by='.lastTimestamp' | grep -i "io\|storage\|volume"

   # Find the node running the VMI
   $ kubectl get vmi <vmi-name> -n <vm-namespace> \
     -o jsonpath='{.status.nodeName}'

   # Check virt-handler logs on that node
   $ kubectl logs -n $NAMESPACE \
     $(kubectl get pod -n $NAMESPACE \
       -l kubevirt.io=virt-handler \
       --field-selector spec.nodeName=<node-name> \
       -o name)
   ```

4. If the reason is `PausedByMigrationMonitor`, check whether a migration is
   in progress or stuck:

   ```bash
   $ kubectl get vmim -n <vm-namespace>
   $ kubectl describe vmim <migration-name> -n <vm-namespace>
   ```

## Mitigation

### Storage I/O error (`PausedIOError`)

1. Identify and resolve the underlying storage issue (disconnected volume,
   failed CSI driver, or full backing store).
2. Once storage is healthy, unpause the VM:

   ```bash
   $ virtctl unpause vm <vm-name> -n <vm-namespace>
   ```

3. If the storage issue cannot be resolved quickly and the VM must be
   restarted, wait until the volume is accessible before doing so — restarting
   without resolving the storage issue causes the VM to pause again
   immediately:

   ```bash
   $ virtctl restart <vm-name> -n <vm-namespace>
   ```

### User pause (`PausedByUser`)

If the pause was unintentional or the maintenance window is over, unpause the
VM:

```bash
$ virtctl unpause vm <vm-name> -n <vm-namespace>
```

### Migration monitor pause (`PausedByMigrationMonitor`)

If a migration is stuck and the VM has been paused for an extended period,
cancel the migration. The VM resumes automatically on the source node:

```bash
# Check migration status
$ kubectl get vmim -n <vm-namespace>

# Cancel the stuck migration
$ virtctl migrate-cancel <vm-name> -n <vm-namespace>
```

<!--DS: If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.-->
<!--USstart-->
If you cannot resolve the issue, see the following resources:

- [OKD Help](https://okd.io/docs/community/help/)
- [#virtualization Slack channel](https://kubernetes.slack.com/channels/virtualization)
<!--USend-->
