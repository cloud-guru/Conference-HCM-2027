# 8 GPU trên một node chưa chắc bằng nhau: PCIe topology của HGX B300 và cách Kubernetes nhìn thấy nó

*Blog kỹ thuật · 12/2026*

Bài này mổ một node HGX B300 thật để xem GPU, NIC và CPU nối với nhau thế nào, chỉ ra ba cái bẫy khi chạy workload multi-GPU trên đó bằng Kubernetes (device plugin + Topology Manager), rồi trình bày cách giải: cấu hình đúng cho cách làm hiện tại, và cách DRA giải quyết tận gốc.

---

## Mục lục

1. Vấn đề: scheduler chỉ thấy "8 GPU"
2. Topology thật của một node B300
3. Ba cái bẫy
4. Cách xử lý với device plugin
5. Cách xử lý với DRA
6. Tóm tắt

---

## 1. Vấn đề: scheduler chỉ thấy "8 GPU"

Với device plugin, Kubernetes nhìn node này như sau:

```
node-b300:
  nvidia.com/gpu: 8
  rdma/ib:        8      (nếu có thêm SR-IOV / RDMA device plugin)
```

Một pod xin `nvidia.com/gpu: 2` và `rdma/ib: 2` sẽ nhận **hai GPU bất kỳ và hai NIC bất kỳ**. Scheduler không biết GPU nào ở gần NIC nào. Trong khi đó, với GPUDirect RDMA (NCCL liên node, truyền KV cache bằng NIXL/UCX trong mô hình prefill/decode disaggregation), dữ liệu đi **thẳng từ VRAM ra NIC qua PCIe**. Đường PCIe giữa GPU và NIC quyết định băng thông.

GPU↔GPU trong node đi qua NVLink/NVSwitch nên không bị ảnh hưởng. Topology PCIe quan trọng cho:

- GPU ↔ NIC: RDMA liên node
- GPU ↔ NVMe: GPUDirect Storage
- GPU ↔ CPU/RAM: H2D/D2H, KV cache offload

---

## 2. Topology thật của một node B300

Phần cứng đo được:

| | |
|---|---|
| GPU | 8× NVIDIA B300 SXM6, NVLink 5 qua NVSwitch (`NV18`) |
| CPU | 2× Intel Xeon 6767P, bật **SNC2** → **4 NUMA node** |
| NIC compute | 8× ConnectX-8 (một con mỗi GPU), PCIe switch tích hợp |
| NIC khác | 1× BlueField-3 (sau switch Broadcom PEX890xx Gen5), 1× ConnectX-7 4 cổng 100G HDR |
| OS / driver | Ubuntu 24.04, kernel 6.8, NVIDIA driver 580 |

### Toàn cảnh node

```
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
                    NVSwitch (NVLink 5, 1.8 TB/s mỗi GPU)
```

Mỗi NUMA có **2 GPU** và **2 ConnectX-8**. Sơ đồ bỏ bớt hai card phụ: BlueField-3 (north-south, `mlx5_2`/`mlx5_3`) nằm sau một switch Broadcom ở NUMA 0, và một ConnectX-7 4 cổng (`mlx5_7..10`) cắm thẳng vào CPU ở NUMA 2.

### Zoom vào một cặp GPU + NIC

Đường đi trong sysfs của GPU0 và NIC của nó:

```
GPU0   /sys/devices/pci0000:14/14:02.0/15:00.0/16:02.0/18:00.0/19:00.0/1a:00.0
NIC0   /sys/devices/pci0000:14/14:02.0/15:00.0/16:00.0/17:00.0
```

Vẽ ra:

```
          CPU root port 14:02.0
                    │  PCIe Gen5 x16 (~63 GB/s)
  ┌─────────────────┴───── ConnectX-8 ────────────────────────────┐
  │              15:00.0   (switch PCIe bên trong)                │
  │       ┌─────────┴─────────┐                                   │
  │    16:00.0             16:02.0                                │
  │       │                   │                                   │
  │    17:00.0             18:00.0 ── 19:00.0                     │
  │  NIC mlx5_0                          │                        │
  └──────────────────────────────────────┼────────────────────────┘
                                         │  PCIe Gen6 x16 (~128 GB/s)
                                      1a:00.0  GPU0
```

Có hai điểm đáng chú ý:

- **GPU và NIC của nó gặp nhau bên trong switch của CX-8**, cả hai nhánh đều chạy PCIe Gen6 x16, không phải đi lên CPU. Link từ CX-8 lên CPU chỉ là Gen5 x16 (Xeon 6 chưa có Gen6), nên mọi đường phải đi qua CPU chỉ còn một nửa băng thông link.
- `nvidia-smi topo -m` báo cặp này là **`PXB`** chứ không phải `PIX`, vì GPU nằm sau nhiều tầng bridge. `PXB` ở đây vẫn là mức tốt nhất có thể đạt được, không phải dấu hiệu cấu hình sai.

### Ma trận GPU ↔ NIC (rút gọn từ `nvidia-smi topo -m`)

```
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

- `PXB`: cùng switch (trong CX-8), không qua CPU. Đây là mức muốn có.
- `NODE`: phải qua CPU, nhưng vẫn cùng NUMA.
- `SYS`: qua CPU rồi qua UPI sang socket khác. Tệ nhất.

---

## 3. Ba cái bẫy

### Bẫy 1: tên NIC không đi theo số GPU

Nhìn ma trận trên, rất dễ đoán rằng "GPU *i* dùng `mlx5_i`". Đoán như vậy là sai:

```
GPU   0       1       2       3       4       5        6        7
NIC   mlx5_0  mlx5_1  mlx5_4  mlx5_5  mlx5_6  mlx5_11  mlx5_12  mlx5_13
```

Kernel đặt tên `mlx5_N` theo thứ tự PCI bus. BlueField-3 (bus `4e`, 2 port: `mlx5_2`, `mlx5_3`) và ConnectX-7 (bus `a8`, 4 port: `mlx5_7..10`) chen vào giữa, nên NIC của GPU5 thành `mlx5_11`. Nếu ai đó viết tay `NCCL_IB_HCA=mlx5_0,...,mlx5_7` hoặc gán `UCX_NET_DEVICES=mlx5_${GPU_ID}:1` cho từng worker, thì:

- GPU2 sẽ dùng `mlx5_2`, một cổng Ethernet của BlueField. Sai NIC.
- GPU5 sẽ dùng `mlx5_5`, NIC của GPU3 ở NUMA khác. Đường đi thành `SYS`.

Mapping này còn có thể **khác giữa các node** nếu card phụ cắm khác slot. Đừng copy từ node này sang node kia.

### Bẫy 2: SNC2 làm NUMA hẹp, Topology Manager từ chối pod

Topology Manager của kubelet căn chỉnh CPU, memory và device theo **NUMA node mà kernel thấy**. BIOS đang bật SNC2, nên node có 4 NUMA với **2 GPU mỗi NUMA**.

```
policy single-numa-node, pod xin 4 GPU + 16 CPU (Guaranteed)
   -> không NUMA nào có 4 GPU
   -> kubelet từ chối: TopologyAffinityError
   -> pod Failed; scheduler không biết lý do, pod mới có thể lại vào đúng node này
```

`restricted` cũng gặp cùng vấn đề với pod 4 hoặc 8 GPU. `best-effort` cho pod chạy nhưng không đảm bảo gì. Nghĩa là trên node B300 cấu hình SNC2, policy chặt chỉ hợp với pod **≤ 2 GPU**.

### Bẫy 3: "cùng NUMA" chưa phải "cùng switch", và NIC "đang chạy" có thể là NIC chậm nhất

Topology Manager chỉ đảm bảo GPU và NIC **cùng NUMA**. Ở NUMA 2, GPU4 có tới 7 NIC cùng NUMA (`mlx5_6`..`mlx5_11`), nhưng chỉ `mlx5_6` là `PXB`. Sáu NIC còn lại đều được Topology Manager coi là "căn đúng".

Tệ hơn là ConnectX-7 trên NUMA 2:

```
ConnectX-7, 4 cổng × 100 Gb/s HDR = 400 Gb/s phía mạng
        │
  PCIe Gen4 x2  ≈ 31.5 Gb/s ≈ 3.9 GB/s phía host      <- nút cổ chai ~13 lần
        │
  root port CPU (NUMA 2)
```

Tại thời điểm đo, **các cổng ConnectX-8 đều chưa lên link**, chỉ 4 cổng của CX-7 là `ACTIVE`. NCCL và UCX tự loại các cổng down, nên mọi lưu lượng RDMA của node sẽ dồn vào CX-7: khoảng 3.9 GB/s cho cả 8 GPU, và GPU ở NUMA 0, 1, 3 còn phải đi `SYS`. Job vẫn chạy, không báo lỗi, chỉ chậm. Đây là loại lỗi khó phát hiện nhất.

---

## 4. Cách xử lý với device plugin (làm được ngay)

**1. Lấy mapping GPU↔NIC từ chính node, đừng suy theo tên.**

```bash
nvidia-smi topo -m                                   # tìm cột PXB/PIX của mỗi GPU
for d in /sys/class/infiniband/*; do echo "$(basename $d) $(readlink -f $d/device)"; done
cat /sys/class/infiniband/*/ports/1/state            # cổng nào ACTIVE
```

**2. Khóa NIC compute rõ ràng.** Liệt kê đúng 8 CX-8 và loại CX-7 cùng BlueField:

```bash
NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_4,mlx5_5,mlx5_6,mlx5_11,mlx5_12,mlx5_13
```

Dấu `=` thứ hai nghĩa là "khớp tên chính xác", để `mlx5_1` không khớp luôn `mlx5_10`, `mlx5_11`. Khi các NIC này đã up, NCCL tự dò sysfs và gán mỗi GPU với NIC gần nhất. Với NIXL/UCX trong worker một GPU, đặt `UCX_NET_DEVICES` theo bảng mapping ở Bẫy 1, không theo `mlx5_${GPU_ID}`.

**3. Kiểm tra link trước khi chạy job.** Một node mà cổng CX-8 đang down thì nên bị taint hoặc cordon, thay vì để job lặng lẽ rơi xuống CX-7. Tốt nhất là đưa việc này vào health check của node, ví dụ NVSentinel hoặc node-problem-detector.

**4. Chọn NUMA layout phù hợp với kích thước pod.**

```
Pod ≤ 2 GPU   -> giữ SNC2, Topology Manager single-numa-node, scope=pod
Pod 4 GPU     -> tắt SNC trong BIOS (2 NUMA × 4 GPU), hoặc dùng best-effort
Pod 8 GPU     -> Topology Manager không giúp được gì; để none/best-effort
```

---

## 5. Cách xử lý với DRA (giải quyết tận gốc)

Với DRA (Dynamic Resource Allocation), driver GPU và driver NIC công bố từng thiết bị kèm thuộc tính, trong đó có thuộc tính chuẩn `resource.kubernetes.io/pcieRoot`. Trên node này, GPU và NIC của nó luôn chung một PCIe root:

```
GPU0 + mlx5_0   -> pci0000:14
GPU5 + mlx5_11  -> pci0000:b7
```

Như vậy chỉ cần ràng buộc "chung pcieRoot" là scheduler tự chọn đúng cặp, không cần biết tên `mlx5_N`:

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
          deviceClassName: rdma.example.com     # DeviceClass của driver NIC
          selectors:
          - cel: {expression: 'device.attributes["rdma.example.com"].linkUp == true'}
      constraints:
      - requests: [gpu, nic]
        matchAttribute: resource.kubernetes.io/pcieRoot
```

Pod nhiều GPU thì khai từng cặp và ràng buộc **theo từng cặp**. Nếu đặt một `matchAttribute` cho cả 4 GPU thì sẽ không thỏa được, vì 4 GPU nằm ở 4 root khác nhau.

```yaml
      requests: [gpu-0, nic-0, gpu-1, nic-1, ...]
      constraints:
      - {requests: [gpu-0, nic-0], matchAttribute: resource.kubernetes.io/pcieRoot}
      - {requests: [gpu-1, nic-1], matchAttribute: resource.kubernetes.io/pcieRoot}
```

DRA mang lại thêm ba điều so với device plugin:

- **Scheduler quyết định trước khi gán node.** Node nào không đủ cặp GPU+NIC chung root thì không được chọn, nên không còn chuyện pod bị kubelet từ chối sau khi đã gán.
- **Không phụ thuộc tên NIC.** Bẫy 1 biến mất.
- **Lọc được theo trạng thái link** (nếu driver NIC công bố thuộc tính đó). Bẫy 3 biến mất.

Điều kiện cần: cluster bật DRA (GA từ Kubernetes v1.34), driver GPU DRA của NVIDIA, và một driver NIC hỗ trợ DRA có công bố `pcieRoot` (ví dụ DraNet). Tên DeviceClass và thuộc tính `linkUp` trong ví dụ trên là minh họa; hãy kiểm tra ResourceSlice mà driver thực tế công bố:

```bash
kubectl get resourceslices -o yaml | grep -E "name:|pcieRoot"
```

---

## 6. Tóm tắt

```text
Device plugin:
  pod: "cho 2 GPU, 2 NIC"
    -> scheduler: node còn 8 GPU, OK
    -> kubelet Topology Manager: chỉ căn theo NUMA
    -> có thể: sai switch / TopologyAffinityError / NIC chậm

DRA:
  pod: "cho GPU + NIC chung pcieRoot, link up"
    -> scheduler: chỉ chọn node có cặp thỏa điều kiện
    -> kubelet: gắn đúng thiết bị đã chọn
```

- **B300 thì GPU↔GPU đi NVLink, còn GPU↔NIC đi PCIe.** Mỗi GPU có một ConnectX-8 riêng, nối với nhau ở Gen6 x16 bên trong switch của CX-8.
- **Tên `mlx5_N` không đi theo số GPU.** Luôn lấy mapping từ `nvidia-smi topo -m` của chính node đó.
- **SNC2 làm mỗi NUMA chỉ còn 2 GPU.** Cấu hình BIOS phải khớp với kích thước pod nếu dùng Topology Manager chặt.
- **"Cùng NUMA" chưa phải "cùng switch".** Một NIC đang up nhưng cắm PCIe x2 có thể bóp cả node mà không báo lỗi.
- **DRA với `matchAttribute: pcieRoot`** đưa toàn bộ thông tin topology lên scheduler, thay cho việc đoán ở kubelet.
