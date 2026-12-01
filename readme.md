# HTCondor 集群用户指南

## GPU 使用注意事项

taishan 的 GPU 分为两类：

- 0-5：纳管到 HTCondor 集群（提交作业会用到）
- 6-9：预留给你在 taishan 上手动调试（不要提交到 HTCondor）

**测试阶段（手动调试）**：使用 GPU 6、7、8 或 9

提交 GPU 作业时，使用 `request_gpus` 申请卡数。HTCondor 通过 `CUDA_VISIBLE_DEVICES` 分配设备，程序从可见设备 `0` 开始访问。

## 集群说明

本集群采用 HTCondor 作为作业调度系统，用于高吞吐量任务的统一调度与资源管理。

在获准登录的 `taishan` 或 `huashan` 提交作业后，HTCondor 会根据作业需求和资源情况选择执行节点。

### 常用命令

- **查看集群资源状态**

  - `condor_status` - 查看集群所有机器状态
  - `condor_status -gpus` - 查看 GPU slot 的详细占用情况
  - `condor_status -gpus -compact` - 查看各节点纳管的 GPU 总数和当前空闲 GPU 数量
  - `condor_status -af Name Cpus` - 查看各节点可用 CPU 数量
- **作业管理**

  - `csub job.submit` 或 `condor_submit job.submit` - 提交作业
  - `cq` 或 `condor_q` - 查看当前用户的所有作业状态
  - `condor_q -global -allusers` - 查看整个 Condor pool 中所有 schedd 的作业；当任务是在 `huashan` 提交、但你在 `taishan` 上排查时，使用这条命令
  - `cq <username>` - 查看指定用户的作业状态
  - `cq -l <jobid>` - 查看作业详细信息
  - `cq -run` - 查看正在运行的作业及其分配的机器
  - `condor_rm <jobid>` - 删除指定作业
  - `condor_rm -all` - 删除当前用户的所有作业
  - `condor_tail <jobid>` - 查看运行中作业的实时输出
- **作业优先级调整**

  - `condor_prio -p +15 <jobid>` - 提高作业优先级
  - `condor_prio -p -15 <jobid>` - 降低作业优先级
- **问题排查**

  - `cq -better-analyze <jobid>` - 分析作业与资源匹配情况
  - `condor_tail <jobid>` - 查看运行中作业的实时输出

## 集群硬件资源

节点状态核对于 2026-12-01。硬件配置、磁盘和挂载信息见[服务器资源清单](./servers/README.md)。

### HTCondor 节点与接入状态

| 服务器 | 业务 IP | 位置 | 状态 |
| ------ | ------- | ---- | ---- |
| taishan | `192.168.62.221` | 6C209C，柜 17，12U-15U | 已纳管 |
| huashan | `192.168.62.191` | 6C209C，柜 17，2U-5U | 已纳管 |
| hengshan | `192.168.62.192` | 6C209C，柜 17，7U-10U | 已纳管 |
| tianshuisong | `192.168.62.187` | 6C209C，柜 16，9U-12U | 已登记，暂无执行槽 |
| shuitianxu | `192.168.62.188` | 6C209C，柜 16，14U-17U | 已登记，暂无执行槽 |
| ditiantai | `192.168.62.189` | 6C209C，柜 16，19U-22U | 已纳管 |
| shanshuimeng | `192.168.62.190` | 6C209C，柜 16，24U-27U | 已纳管 |
| shanfenggu | `192.168.62.181` | 6C209C，柜 15，2U-7U | 已纳管 |
| tiandipi | `192.168.62.194` | 6C209C，柜 18，3U-8U | 已纳管 |

### 共享存储

共享存储可以理解为多台服务器共用的文件夹，用来存放代码、数据和运行环境，减少重复复制。

- `/mnt/cephfs`：由多台存储服务器共同提供的 CephFS 共享目录，新项目建议使用。
- `/mnt/net1`：由 `fengtianxiaoxu` 通过 NFS 提供的共享目录。

在已挂载相应目录且有权限的服务器上，相同路径访问的是同一份文件。`/mnt/cephfs` 和 `/mnt/net1` 是两套独立存储，内容不会自动同步。各节点的挂载情况见[共享存储映射](./servers/README.md#共享存储映射)。

共享存储和 HTCondor 文件传输可以同时使用：代码可传到执行节点的临时目录，环境和数据仍通过共享路径访问。`initialdir`、程序工作目录、结果回传位置的区别，以及三种方式的完整实践，见[共享存储、文件传输与作业目录](./storage/README.md)。

#### 文件应该放在哪里

| 路径 | 存储类型 | 适合存放 |
| --- | --- | --- |
| `/mnt/cephfs/<用户名>/` | CephFS HDD 容量区 | 项目代码、数据集、模型文件、计算结果等 |
| `/mnt/cephfs/hot-small/<用户名>/` | CephFS NVMe 区 | Python/Conda 环境、经常访问的小文件；避免堆放大型数据集 |
| `/mnt/net1/` | 原有 NFS 共享存储 | 已存放在这里的数据和运行环境 |

新项目建议在 `/mnt/cephfs/<用户名>/` 下组织文件，需要频繁访问的小文件和运行环境可放到 `hot-small` 下的个人目录。

强烈建议将 Conda 环境安装到 `/mnt/cephfs/hot-small/<用户名>/` 下面，速度快几倍。

## 使用规范

纳管 GPU 通过 HTCondor 申请。手动调试请使用管理员开放的节点和预留 GPU。SSH 登录及作业内调试权限由管理员配置。

## Condor 系统

[condor 用户手册](https://htcondor.readthedocs.io/en/latest/users-manual/index.html)

### 提交资源说明

- 使用 `request_cpus`、`request_memory` 和 `request_gpus` 申请资源。纯 CPU 作业可省略 `request_gpus` 或设为 `0`。
- 使用 `condor_status -gpus -compact` 查看 GPU 型号、总数和空闲数。查询指定节点的执行槽：

  ```bash
  condor_status -constraint 'Machine == "shanfenggu" || Machine == "tiandipi"' \
    -af Machine Name State Activity GPUs TotalSlotGPUs
  ```

- 在提交文件中使用 `requirements` 指定节点，使用 `require_gpus` 筛选 GPU。以下示例申请 `shanfenggu` 的一张 H200 NVL：

  ```condor
  request_gpus = 1
  requirements = (TARGET.Machine == "shanfenggu")
  require_gpus = (Capability == 9.0)
  ```

  申请 `tiandipi` 的 RTX 5090 时，将节点名改为 `tiandipi`，计算能力改为 `12.0`。已有节点约束时，用 `&&` 合并。作业等待时可用 `condor_q -better-analyze <作业号>` 查看匹配原因。[HTCondor GPU 作业文档](https://htcondor.readthedocs.io/en/24.x/users-manual/submitting-a-job.html#jobs-that-require-gpus)

### 运行示例

HTCondor 支持多种编程语言和框架。以下是常见的使用场景：

- **[C/CUDA 程序](./C/)** - 包含 CUDA GPU 程序的编译和提交示例
- **[Python 程序](./Python/)** - 使用 `/mnt/cephfs/hot-small/dsyan/anaconda3` 中已有的环境，包含个人环境配置和作业提交示例
- **[存储与文件传输](./storage/README.md)** - 三个小型 CPU 示例，比较文件回传、共享数据和全部共享模式
- **[占用 GPU 示例](./holdGPU/)** - 展示如何在特定机器上占用 GPU 并查看分配的 GPU ID

每个目录中都包含完整的示例代码、配置文件和详细说明。请根据您的需求查看相应的示例。

### 作业优先级管理

有时，你想运行一些快速测试，但你已经提交了一堆长时间运行的任务。可以使用以下命令调整作业优先级：

- 提高优先级：`condor_prio -p +15 <jobid>`
- 降低优先级：`condor_prio -p -15 <jobid>`

默认优先级是0，数字越大优先级越高。

## 排查问题

检查作业要求匹配：

```
cq -better-analyze 566396.0
```

使用 `condor_q` 命令详细查看：

```
cq -l 565618.0
```

如果需要在 `taishan` 上查看整个 pool 里所有 schedd 的任务，例如排查 `huashan` 上提交的作业，可以使用：

```
condor_q -global -allusers
```

查看某台机器的 `startd` 配置时，这两个命令通常搭配使用：先查 `MyAddress`，再按地址读取配置摘要。

```bash
condor_status -startd -af MyAddress Name
condor_config_val -address "<MyAddress>" -summary
```

在每台机器的 `/var/log/condor/` 下有 `job/` 目录。

在执行节点上查看 job 的详细信息：`/var/log/condor/StarterLog.slot*`
