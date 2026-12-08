
# Lab 10 – GPU Programming Models

## 1. Introduction

In this lab, I worked with four different programming models:

- OpenMP
- OpenACC
- CUDA
- OpenCL

The goal was to compile and run the examples, compare the results, and check if my computer could use the GPU for these programs.

## 2. My Computer and Software

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 5 5625U |
| CPU architecture | AMD Zen 3 |
| CPU threads | 12 |
| GPU | Integrated AMD Radeon Graphics |
| Operating system | Ubuntu 24.04.4 LTS |
| Environment | WSL2 |
| Compiler | GCC 13.3.0 |
| Host operating system | Windows 11 |

My computer has an integrated AMD GPU. It does not have an NVIDIA GPU.

## 3. OpenMP

First, I tested the OpenMP examples. I compiled both programs using GCC with the `-fopenmp` option.

Both programs ran successfully on the CPU.

| Program | Execution time |
|---|---:|
| StreamTriad_par1 | 0.049261 seconds |
| StreamTriad_par2 | 0.053609 seconds |

I also tried to run the programs on the GPU, but GPU offloading was not available in my WSL2 environment. Only the host CPU device was available.

![OpenMP par1 result](screenshots/omp_par1_result.png)

![OpenMP par2 result](screenshots/omp_par2_result.png)

## 4. OpenACC

Next, I tested the OpenACC examples. I compiled the programs using GCC with the `-fopenacc` option.

All seven programs compiled and ran successfully on the CPU.

| Program | Execution time |
|---|---:|
| StreamTriad_par1 | 0.046139 seconds |
| StreamTriad_par2 | 0.052972 seconds |
| StreamTriad_par3 | 0.046105 seconds |
| StreamTriad_par4 | 0.046121 seconds |
| StreamTriad_kern1 | 0.045889 seconds |
| StreamTriad_kern2 | 0.046398 seconds |
| StreamTriad_kern3 | 0.047270 seconds |

I also tried to select an NVIDIA and AMD GPU, but neither device type was supported. Therefore, I could not test OpenACC GPU execution.

![OpenACC results](screenshots/openacc_execution_results.png)

## 5. CUDA

I could not compile or run the CUDA examples because CUDA requires an NVIDIA GPU and the CUDA toolkit.

My computer has an integrated AMD GPU, and `nvcc` and `nvidia-smi` were not available in my environment.

![CUDA not available](screenshots/cuda_not_available.png)

## 6. OpenCL

I installed the OpenCL libraries and headers and successfully compiled the example.

However, when I tried to run it, no OpenCL platform was found. The `clinfo` command also reported zero available platforms.

This means that OpenCL could not access a GPU or another supported device in my WSL2 environment.

![OpenCL result](screenshots/opencl_no_platform.png)

## 7. Comparison and Portability

During this lab, I noticed that the programming models have different requirements.

- **OpenMP** was the easiest to test because it worked directly on my CPU.
- **OpenACC** programs compiled and ran on the CPU, but GPU execution was not available.
- **CUDA** could not be tested because I do not have an NVIDIA GPU.
- **OpenCL** compiled, but no available platform was found.

OpenMP and OpenACC were useful for testing parallel programming on my CPU. CUDA and OpenCL required additional GPU support that was not available in my environment.

## 8. Conclusion

This lab helped me understand the differences between OpenMP, OpenACC, CUDA, and OpenCL.

I was able to run the OpenMP and OpenACC examples on my CPU. However, I could not test GPU execution because of the hardware and WSL2 limitations.

I also learned that having a GPU does not always mean that every GPU programming model will work. The required drivers, libraries, and hardware support are also important.

## 9. GPU Architecture Evolution (Bonus)

GPUs were originally designed mainly for graphics and games. Over time, they became more powerful and started being used for scientific calculations and artificial intelligence.

Technologies like CUDA and OpenCL made it possible to use GPUs for more than graphics.

Modern GPUs have more processing units, faster memory, and special hardware for AI tasks. Companies like NVIDIA, AMD, and Intel continue to develop new GPU architectures.

Today, GPUs are important for graphics, research, machine learning, and large data processing.

