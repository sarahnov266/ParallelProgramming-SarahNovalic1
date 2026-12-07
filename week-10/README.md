# Lab 10 – GPU Programming Models

## 1. Introduction

In this lab, I worked with four different programming models:

- OpenMP
- OpenACC
- CUDA
- OpenCL

The goal was to compile and run the examples, check how they work, and compare these programming models.

I also checked if my computer could use the GPU for these programs.

## 2. My Computer and Software

These are the hardware and software specifications of my computer:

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

First, I tested the OpenMP examples.

I compiled and ran these two programs:

- StreamTriad_par1.c
- StreamTriad_par2.c

Both programs compiled and ran successfully.

The results were:

| Program | Average runtime |
|---|---:|
| StreamTriad_par1 | 0.049261 seconds |
| StreamTriad_par2 | 0.053609 seconds |

After that, I checked if the programs could run on the GPU.

I used the command `OMP_TARGET_OFFLOAD=MANDATORY` for both programs.

Both programs showed this message:

`OMP_TARGET_OFFLOAD is set to MANDATORY, but only the host device is available`

This means that only the CPU was available. The GPU could not be used for OpenMP offloading in my WSL2 environment.

I also checked if the required GPU plugins were available, but GCC could not find them.

### Screenshots

![OpenMP par1 result](screenshots/omp_par1_result.png)

![OpenMP par2 result](screenshots/omp_par2_result.png)

## 4. OpenACC

Next, I tested the OpenACC examples.

All seven programs compiled and ran successfully:

- StreamTriad_par1
- StreamTriad_par2
- StreamTriad_par3
- StreamTriad_par4
- StreamTriad_kern1
- StreamTriad_kern2
- StreamTriad_kern3

The results were:

| Program | Average runtime |
|---|---:|
| StreamTriad_par1 | 0.046139 seconds |
| StreamTriad_par2 | 0.052972 seconds |
| StreamTriad_par3 | 0.046105 seconds |
| StreamTriad_par4 | 0.046121 seconds |
| StreamTriad_kern1 | 0.045889 seconds |
| StreamTriad_kern2 | 0.046398 seconds |
| StreamTriad_kern3 | 0.047270 seconds |

I also tried to select NVIDIA and Radeon devices, but both were reported as unsupported.

The programs ran successfully, but I could not confirm that they used the GPU. Because of this, I cannot say that these results came from GPU execution.

### Screenshot

![OpenACC execution results](screenshots/openacc_execution_results.png)

## 5. CUDA

I tried to check the CUDA examples, but I could not compile or run them.

The reason is that the `nvcc` command was not available on my computer. The `nvidia-smi` command was also not available.

My computer has an AMD Radeon GPU, not an NVIDIA GPU.

CUDA is made for NVIDIA GPUs, so I could not test it in my current environment.

### Screenshot

![CUDA unavailable](screenshots/cuda_not_available.png)

## 6. OpenCL

For OpenCL, I installed the required development libraries and headers.

I was able to compile the examples successfully. However, when I tried to run the StreamTriad program, I got this error:

`EZCL_DEVTYPE_INIT: Error with clGetDeviceIDs call`

I also used the `clinfo` command. It showed:

`Number of platforms 0`

This means that OpenCL could not find any available platform or device.

So, the program compiled, but I could not run it because there was no working OpenCL platform in my environment.

### Screenshot

![OpenCL platform unavailable](screenshots/opencl_no_platform.png)

## 7. Comparison of the Four Models

| Model | How it works | My result |
|---|---|---|
| OpenMP | Uses simple directives to make programs run in parallel | Programs ran on CPU, but GPU was not available |
| OpenACC | Uses directives to make GPU programming easier | Programs compiled and ran, but GPU use was not confirmed |
| CUDA | Used for programming NVIDIA GPUs | I could not test it because I did not have the required NVIDIA tools and GPU |
| OpenCL | Can be used with different types of processors and GPUs | Programs compiled, but no OpenCL platform was found |

## 8. Portability

Portability means that a program can work on different computers and hardware.

OpenMP and OpenACC use directives. This makes it easier to add parallel programming to existing code. They can work with different hardware if the compiler and the required software support it.

CUDA is mainly used with NVIDIA GPUs. This makes it a good choice for NVIDIA systems, but it is not as easy to use on other GPU brands.

OpenCL is an open standard. It can work with different types of hardware, such as CPUs and GPUs. However, the computer still needs the correct drivers and OpenCL support.

From this lab, I learned that a program can compile successfully but still cannot run on a GPU. The hardware, compiler, drivers, and runtime support are all important.

## 9. Conclusion

In this lab, I tested four different programming models: OpenMP, OpenACC, CUDA, and OpenCL.

I was able to compile and run the OpenMP and OpenACC examples. However, GPU execution was not available or could not be confirmed in my environment.

I could not test CUDA because I did not have an NVIDIA GPU or the CUDA compiler.

The OpenCL examples compiled successfully, but the program could not find an available OpenCL platform.

The main thing I learned is that GPU programming depends not only on the code, but also on the hardware and software support. Even when a program compiles, this does not always mean that it can run on a GPU.
EOF
