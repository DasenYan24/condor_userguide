# 在 HTCondor 集群中运行 C/CUDA 程序

本目录包含在 HTCondor 集群中运行 C/CUDA 程序的示例和说明。

本例启用文件传输：可执行程序送到执行节点的临时工作目录运行，`initialdir` 指定提交端项目目录。提交前需在该目录创建 `logs/`；程序自己的结果文件与标准输出是不同的文件。路径解释、结果回传和共享数据用法见[共享存储、文件传输与作业目录](../storage/README.md)。

## 目录结构

- `test.cu` - CUDA 示例程序
- `Makefile` - 编译配置文件
- `job.submit` - HTCondor 作业提交文件

## 使用步骤

### 1. 准备程序

首先需要准备您的 C/CUDA 程序。示例程序 `test.cu` 展示了一个简单的 GPU 睡眠程序。

### 2. 编译程序

使用提供的 Makefile 编译程序：

```bash
make
```

默认编译生成适用于 RTX 3090 和 RTX 4090 的 `x.run`。其他显卡的编译方式见 [CUDA 能力要求](#cuda-能力要求)。

### 3. 创建提交文件

在 `C` 项目目录中修改 `job.submit` 的参数。

- `initialdir` - 默认使用提交命令所在的项目目录
- `request_GPUs` - 设置所需的 GPU 数量
- `requestMemory` - 设置所需的内存大小（MB）
- `Arguments` - 设置传递给程序的参数

### 4. 提交作业

```bash
mkdir -p logs
csub job.submit
```

或

```bash
condor_submit job.submit
```

### 5. 监控作业

查看作业状态：

```bash
cq
```

查看作业详细信息：

```bash
cq -l <jobid>
```

## 注意事项

### GPU 使用规范

1. 在 `taishan` 手动测试时，用 `CUDA_VISIBLE_DEVICES` 选择一张预留卡，例如物理 GPU 6。

   ```bash
   CUDA_VISIBLE_DEVICES=6 ./x.run 10
   ```

2. 提交作业时，由 HTCondor 设置 `CUDA_VISIBLE_DEVICES`。单卡程序使用可见设备 `0`，多卡程序按可见设备数依次访问。

### 短作业优化

如果您的程序运行时间少于 30 分钟，可以在 `job.submit` 中启用短作业标志：

```
+SHORT_JOB=true
```

这样可以同时使用短作业集群和长作业集群的资源。

### 指定运行节点

用 `requirements` 指定节点，保留与程序匹配的 `require_gpus`。提交前可[查询节点状态](../readme.md#提交资源说明)。

```
Requirements = (TARGET.Machine=="taishan") || (TARGET.Machine=="huashan")
```

### CUDA 能力要求

针对目标显卡重新编译，并在 `job.submit` 中替换原有的 GPU 条件。编译需要使用支持对应架构的 CUDA Toolkit。

| 节点 | GPU | 编译架构 | `require_gpus` |
| --- | --- | --- | --- |
| shanfenggu | H200 NVL | `sm_90` | `Capability == 9.0` |
| tiandipi | RTX 5090 | `sm_120` | `Capability == 12.0` |

例如，为 H200 NVL 编译：

```bash
make FLAGS='-O3 -gencode arch=compute_90,code=sm_90'
```

在提交文件中设置：

```condor
requirements = (TARGET.Machine == "shanfenggu")
require_gpus = (Capability == 9.0)
```

为 RTX 5090 编译：

```bash
make FLAGS='-O3 -gencode arch=compute_120,code=sm_120'
```

将提交文件中的节点改为 `tiandipi`，GPU 条件改为 `Capability == 12.0`。跨架构程序可包含各目标设备代码或兼容的 PTX，编译后应在目标节点验证。[NVIDIA Hopper 兼容性指南](https://docs.nvidia.com/cuda/hopper-compatibility-guide/) · [NVIDIA Blackwell 兼容性指南](https://docs.nvidia.com/cuda/blackwell-compatibility-guide/)

## 故障排查

如果作业无法运行，使用以下命令分析原因：

```bash
cq -better-analyze <jobid>
```

查看运行日志：

- 标准输出：`logs/job_<ClusterId>.<ProcId>.out`
- 错误输出：`logs/job_<ClusterId>.<ProcId>.err`
- HTCondor 日志：`logs/job_<ClusterId>.log`
