# KubeVirtBlockIOLatencyHigh

## Meaning

One or more virtual machines recorded block I/O slower than 1 second.

The alert is cluster-wide. It fires once while any virtual machine is
affected, and its value is the number of affected virtual machines. It
does not fire separately for each virtual machine.

The expression compares
`kubevirt_vmi_storage_io_latency_seconds_count` with the one-second
histogram bucket over 5 minutes. The condition has to hold for 5 minutes.
That bucket's `le` label is `1` or `1.0`, depending on the Prometheus
version. It is the highest finite bucket of the histogram. Libvirt stores
histogram bin starts as 32-bit nanosecond values, so the histogram cannot
split latencies above about 4 seconds. KubeVirt's buckets stop at 1 second.
An operation of 30 seconds or more is counted in this same open-ended
bucket, together with every other operation slower than 1 second.

The histogram is the QEMU block-backend latency collected through
libvirt domain statistics. It measures how long the host took to
complete the virtual machine's disk read, write, and flush operations.
It is not guest-internal latency and it is not virt-queue latency.

## Impact

* Disk operations inside the affected guests stall.
* Sustained latency in this bucket, in particular stalls of 30 seconds
  or more, correlates with guest crashes.
* The virtualization operator itself is still running. The warning is
  about storage behavior seen by virtual machines.

## Diagnosis

1. List the affected virtual machines:

   ```promql
   (
     sum by (namespace, name) (
       increase(kubevirt_vmi_storage_io_latency_seconds_count[5m])
     )
     -
     sum by (namespace, name) (
       increase(kubevirt_vmi_storage_io_latency_seconds_bucket{le=~"1|1\\.0"}[5m])
     )
   ) > 0
   ```

2. Split the same tail by disk and operation. `operation` is `read`,
   `write`, or `flush`:

   ```promql
   (
     sum by (namespace, name, node, disk, persistentvolumeclaim, operation) (
       increase(kubevirt_vmi_storage_io_latency_seconds_count[5m])
     )
     -
     sum by (namespace, name, node, disk, persistentvolumeclaim, operation) (
       increase(kubevirt_vmi_storage_io_latency_seconds_bucket{le=~"1|1\\.0"}[5m])
     )
   ) > 0
   ```

   A result on one node or one storage class points at that backend.
   A result on a single virtual machine points at that disk.

3. Identify the node and the backing volume:

   ```bash
   $ kubectl get vmi -n <namespace> <name> -o wide
   ```

   When `persistentvolumeclaim` is set, inspect that claim:

   ```bash
   $ kubectl get pvc -n <namespace> <persistentvolumeclaim>
   ```

   Container disks and other non-PVC volumes leave
   `persistentvolumeclaim` empty. `disk` is the volume name. Read the
   volume source from the virtual machine instance:

   ```bash
   $ kubectl get vmi -n <namespace> <name> -o jsonpath='{.spec.volumes}'
   ```

4. Check the node for slow disk or a saturated storage path:

   ```bash
   $ kubectl describe node <node>
   ```

5. Check virt-launcher for I/O errors on the affected virtual machine:

   ```bash
   $ kubectl get pods -n <namespace> -l kubevirt.io/domain=<name>
   ```

   ```bash
   $ kubectl logs -n <namespace> -l kubevirt.io/domain=<name> -c compute --tail=200
   ```

## Mitigation

* When several virtual machines on one node are affected, cordon that
  node so new virtual machines are not scheduled there. Live-migrate a
  virtual machine only when its `LiveMigratable` condition is `True`:

  ```bash
  $ kubectl get vmi -n <namespace> <name> -o jsonpath='{.status.conditions[?(@.type=="LiveMigratable")].status}'
  ```

  When the condition is `False`, leave the virtual machine in place and
  repair the storage path. A migration request is rejected for a virtual
  machine that is not live-migratable.
* When one claim is affected, check the storage class and the volume
  attachments for that persistent volume before restarting the guest.
* When the guest has already stopped responding, restart it only after
  the backing volume is healthy. A restart does not repair a slow
  storage path.

<!--USstart-->
If you cannot resolve the issue, see the following resources:

- [OKD Help](https://www.okd.io/help/)
- [#virtualization Slack channel](https://kubernetes.slack.com/channels/virtualization)
<!--USend-->

<!--DS: If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.-->
