# PCIe topology on an HGX B300 node, and what Kubernetes does with it

*Conference HCM 2027 · talk notes*

I took one HGX B300 node, mapped how its GPUs, NICs and CPUs are wired, and checked what that wiring means for multi-GPU pods on Kubernetes. The node has three properties that catch people out when they run it with the NVIDIA device plugin and the kubelet Topology Manager. This post walks through each, the workarounds that are available today, and how DRA (Dynamic Resource Allocation) removes the guesswork.

## The scheduler sees a number

With device plugins, Kubernetes sees the node like this:

```text
node-b300:
  nvidia.com/gpu: 8
  rdma/ib:        8      (if an SR-IOV / RDMA device plugin is also installed)
```

A pod that asks for `nvidia.com/gpu: 2` and `rdma/ib: 2` gets any two GPUs and any two NICs. The scheduler has no idea which GPU sits close to which NIC.

That matters for GPUDirect RDMA. NCCL across nodes and NIXL/UCX moving KV cache between prefill and decode workers both send data straight from GPU memory to the NIC over PCIe, so the PCIe path between the two sets the bandwidth. GPU-to-GPU traffic inside the node goes over NVLink and NVSwitch and is unaffected. PCIe topology decides GPU-to-NIC (RDMA), GPU-to-NVMe (GPUDirect Storage) and GPU-to-host memory (copies and KV cache offload).

## What the node looks like

| | |
|---|---|
| GPU | 8x NVIDIA B300 SXM6, NVLink 5 through NVSwitch (`NV18`) |
| CPU | 2x Intel Xeon 6767P with SNC2 enabled, so 4 NUMA nodes |
| Compute NICs | 8x ConnectX-8, one per GPU, each with a built-in PCIe switch |
| Other NICs | 1x BlueField-3 behind a Broadcom PEX890xx Gen5 switch, 1x 4-port ConnectX-7 (100G HDR) |
| Software | Ubuntu 24.04, kernel 6.8, NVIDIA driver 580 |

```text
         Socket 0                                   Socket 1
┌──── NUMA 0 ────┐┌──── NUMA 1 ────┐       ┌──── NUMA 2 ────┐┌──── NUMA 3 ────┐
│ CPU 0-31       ││ CPU 32-63      │══UPI══│ CPU 64-95      ││ CPU 96-127     │
└───┬───────┬────┘└───┬───────┬────┘       └───┬───────┬────┘└───┬───────┬────┘
    │       │         │       │                │       │         │       │
   CX-8    CX-8      CX-8    CX-8             CX-8    CX-8      CX-8    CX-8
  mlx5_0  mlx5_1    mlx5_4  mlx5_5           mlx5_6 mlx5_11   mlx5_12 mlx5_13
    │       │         │       │                │       │         │       │
   GPU0    GPU1      GPU2    GPU3             GPU4    GPU5      GPU6    GPU7
    │       │         │       │                │       │         │       │
    └───────┴─────────┴───────┴───────┬────────┴───────┴─────────┴───────┘
                                      │
                    NVSwitch (NVLink 5, 1.8 TB/s per GPU)
```

Each NUMA node holds two GPUs and two ConnectX-8s. The diagram leaves out two extra cards: the BlueField-3 (north-south traffic, `mlx5_2` and `mlx5_3`) on NUMA 0, and a 4-port ConnectX-7 (`mlx5_7` to `mlx5_10`) plugged straight into a CPU root port on NUMA 2.

### One GPU and its NIC

The sysfs paths for GPU0 and its NIC share a root port:

```text
GPU0   /sys/devices/pci0000:14/14:02.0/15:00.0/16:02.0/18:00.0/19:00.0/1a:00.0
NIC0   /sys/devices/pci0000:14/14:02.0/15:00.0/16:00.0/17:00.0
```

Drawn out:

```text
          CPU root port 14:02.0
                    │  PCIe Gen5 x16 (~63 GB/s)
  ┌─────────────────┴───── ConnectX-8 ────────────────────────────┐
  │              15:00.0   (built-in PCIe switch)                 │
  │       ┌─────────┴─────────┐                                   │
  │    16:00.0             16:02.0                                │
  │       │                   │                                   │
  │    17:00.0             18:00.0 ── 19:00.0                     │
  │  NIC mlx5_0                          │                        │
  └──────────────────────────────────────┼────────────────────────┘
                                         │  PCIe Gen6 x16 (~128 GB/s)
                                      1a:00.0  GPU0
```

GPU0 and `mlx5_0` meet inside the ConnectX-8 switch, and both downstream links run at PCIe Gen6 x16. The uplink to the CPU is Gen5 x16 because Xeon 6 has no Gen6, so any path that has to go through the CPU gets half the link bandwidth.

`nvidia-smi topo -m` reports this pair as `PXB` rather than `PIX`, because the GPU sits behind several bridges. On this board `PXB` is the best you can get, so it does not point to a misconfiguration.

### GPU to NIC matrix

Trimmed from `nvidia-smi topo -m`:

```text
        mlx5_0 mlx5_1 mlx5_4 mlx5_5 mlx5_6 mlx5_7..10 mlx5_11 mlx5_12 mlx5_13   NUMA
GPU0    PXB    NODE   SYS    SYS    SYS    SYS        SYS     SYS     SYS        0
GPU1    NODE   PXB    SYS    SYS    SYS    SYS        SYS     SYS     SYS        0
GPU2    SYS    SYS    PXB    NODE   SYS    SYS        SYS     SYS     SYS        1
GPU3    SYS    SYS    NODE   PXB    SYS    SYS        SYS     SYS     SYS        1
GPU4    SYS    SYS    SYS    SYS    PXB    NODE       NODE    SYS     SYS        2
GPU5    SYS    SYS    SYS    SYS    NODE   NODE       PXB     SYS     SYS        2
GPU6    SYS    SYS    SYS    SYS    SYS    SYS        SYS     PXB     NODE       3
GPU7    SYS    SYS    SYS    SYS    SYS    SYS        SYS     NODE    PXB        3
```

`PXB` means the same switch inside the ConnectX-8, with no trip through the CPU, which is what you want. `NODE` goes through the CPU but stays on one NUMA node. `SYS` goes through the CPU and across UPI to the other socket, the worst case.

## Three traps

### 1. NIC names do not follow GPU numbers

It is tempting to assume GPU *i* uses `mlx5_i`. On this node the mapping is:

```text
GPU   0       1       2       3       4       5        6        7
NIC   mlx5_0  mlx5_1  mlx5_4  mlx5_5  mlx5_6  mlx5_11  mlx5_12  mlx5_13
```

The kernel names `mlx5_N` devices in PCI bus order. The BlueField-3 on bus `4e` takes `mlx5_2` and `mlx5_3`, and the ConnectX-7 on bus `a8` takes `mlx5_7` to `mlx5_10`, so GPU5's NIC ends up as `mlx5_11`. A hand-written `NCCL_IB_HCA=mlx5_0,...,mlx5_7`, or a per-worker `UCX_NET_DEVICES=mlx5_${GPU_ID}:1`, sends GPU2 to a BlueField Ethernet port and GPU5 to GPU3's NIC on another NUMA node, a `SYS` path.

The mapping can also change between nodes when the extra cards sit in different slots, so read it from each node rather than copying it.

### 2. SNC2 shrinks NUMA nodes, and Topology Manager rejects the pod

The kubelet Topology Manager aligns CPUs, memory and devices to the NUMA nodes the kernel reports. With SNC2 on, this node has four NUMA nodes with two GPUs each.

```text
policy single-numa-node, pod asks for 4 GPUs + 16 CPUs (Guaranteed QoS)
   -> no NUMA node has 4 GPUs
   -> kubelet rejects the pod: TopologyAffinityError
   -> pod is Failed; the scheduler does not know why and may place the next one here too
```

`restricted` fails the same way for 4- and 8-GPU pods. `best-effort` admits the pod and promises nothing. On a B300 node with SNC2, the strict policies only suit pods with two GPUs or fewer.

### 3. Same NUMA node is a weaker guarantee than same switch

Topology Manager only promises that the GPU and NIC share a NUMA node. On NUMA 2, GPU4 shares a NUMA node with seven NICs (`mlx5_6` to `mlx5_11`), and only `mlx5_6` is `PXB`. Topology Manager treats the other six as aligned.

The ConnectX-7 on NUMA 2 makes this worse:

```text
ConnectX-7, 4 ports x 100 Gb/s HDR = 400 Gb/s on the network side
        │
  PCIe Gen4 x2  = ~31.5 Gb/s = ~3.9 GB/s on the host side    <- ~13x bottleneck
        │
  CPU root port (NUMA 2)
```

When I measured, every ConnectX-8 port was down and the four ConnectX-7 ports were the only ones `ACTIVE`. NCCL and UCX skip ports that are down, so all RDMA traffic from the node would go through the ConnectX-7: about 3.9 GB/s shared by eight GPUs, with the GPUs on NUMA 0, 1 and 3 also crossing to it over `NODE` or `SYS` paths. Jobs would run, report no errors, and be slow, which makes this the hardest of the three to notice.

## Workarounds with device plugins

Read the GPU-to-NIC mapping from the node itself:

```bash
nvidia-smi topo -m                                   # find the PXB/PIX column for each GPU
for d in /sys/class/infiniband/*; do echo "$(basename $d) $(readlink -f $d/device)"; done
cat /sys/class/infiniband/*/ports/1/state            # which ports are ACTIVE
```

Pin the compute NICs explicitly, listing the eight ConnectX-8s and leaving out the ConnectX-7 and BlueField:

```bash
NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_4,mlx5_5,mlx5_6,mlx5_11,mlx5_12,mlx5_13
```

The second `=` asks for exact name matches, so `mlx5_1` does not also match `mlx5_10` and `mlx5_11`. Once those ports are up, NCCL reads sysfs and pairs each GPU with its nearest NIC on its own. For NIXL/UCX in single-GPU workers, set `UCX_NET_DEVICES` from the mapping table above instead of from `mlx5_${GPU_ID}`.

Check links before scheduling work. A node whose ConnectX-8 ports are down should be tainted or cordoned so jobs do not silently fall back to the ConnectX-7. A node health check such as NVSentinel or node-problem-detector is the right place for this.

Pick the NUMA layout to match pod size:

```text
Pods with <= 2 GPUs  -> keep SNC2, Topology Manager single-numa-node, scope=pod
Pods with 4 GPUs     -> turn SNC off in BIOS (2 NUMA x 4 GPUs), or use best-effort
Pods with 8 GPUs     -> Topology Manager cannot help; use none or best-effort
```

## Fixing it with DRA

With DRA, the GPU driver and the NIC driver publish each device with attributes, including the standard `resource.kubernetes.io/pcieRoot`. On this node every GPU shares a PCIe root with its own NIC:

```text
GPU0 + mlx5_0   -> pci0000:14
GPU5 + mlx5_11  -> pci0000:b7
```

A "same pcieRoot" constraint is enough for the scheduler to pick the right pair, without knowing any `mlx5_N` names:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: gpu-nic-pair
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly: {deviceClassName: gpu.nvidia.com, count: 1}
      - name: nic
        exactly:
          deviceClassName: rdma.example.com     # DeviceClass from the NIC driver
          selectors:
          - cel: {expression: 'device.attributes["rdma.example.com"].linkUp == true'}
      constraints:
      - requests: [gpu, nic]
        matchAttribute: resource.kubernetes.io/pcieRoot
```

For a multi-GPU pod, declare one request per GPU and per NIC and constrain each pair separately. A single `matchAttribute` over four GPUs can never be satisfied, since the four GPUs sit under four different roots.

```yaml
      requests: [gpu-0, nic-0, gpu-1, nic-1, ...]
      constraints:
      - {requests: [gpu-0, nic-0], matchAttribute: resource.kubernetes.io/pcieRoot}
      - {requests: [gpu-1, nic-1], matchAttribute: resource.kubernetes.io/pcieRoot}
```

This addresses all three traps. The scheduler makes the decision before it binds the pod, so a node without enough matching GPU and NIC pairs is never picked and the kubelet has nothing to reject. NIC names stop mattering. If the NIC driver publishes link state, a selector can also skip ports that are down.

You need a cluster with DRA enabled (GA since Kubernetes v1.34), the NVIDIA GPU DRA driver, and a NIC driver with DRA support that publishes `pcieRoot`, such as DraNet. The DeviceClass name and the `linkUp` attribute in the example are placeholders. Check what your drivers actually publish:

```bash
kubectl get resourceslices -o yaml | grep -E "name:|pcieRoot"
```

## Takeaways

```text
Device plugin:
  pod: "give me 2 GPUs and 2 NICs"
    -> scheduler: node has 8 GPUs free, OK
    -> kubelet Topology Manager: aligns by NUMA only
    -> possible outcome: wrong switch / TopologyAffinityError / slow NIC

DRA:
  pod: "give me a GPU and a NIC on the same pcieRoot, link up"
    -> scheduler: only picks nodes that have such a pair
    -> kubelet: attaches the devices that were picked
```

- On B300, GPU-to-GPU traffic uses NVLink and GPU-to-NIC traffic uses PCIe. Each GPU has its own ConnectX-8, and the pair talks at Gen6 x16 inside the ConnectX-8 switch.
- `mlx5_N` names do not follow GPU numbers. Read the mapping from `nvidia-smi topo -m` on each node.
- SNC2 leaves two GPUs per NUMA node. If you use a strict Topology Manager policy, the BIOS setting has to fit your pod sizes.
- An active NIC on a PCIe x2 link can throttle a whole node without any error.
- DRA with `matchAttribute: pcieRoot` lets the scheduler place GPU and NIC pairs by topology, which the kubelet can only approximate by NUMA node.
