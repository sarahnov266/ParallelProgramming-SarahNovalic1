# Lab 09 – GPU Architectures and GPU Programming

## 1. Introduction

In this lab, I used BabelStream to test the memory speed of my computer. I worked with two programming models: OpenMP and OpenCL.

I used OpenMP to run the test on my CPU and OpenCL to run it on my AMD integrated GPU. I also compared their results to see which one had better performance.

BabelStream tests five operations: Copy, Mul, Add, Triad and Dot.

## 2. Hardware and Software

The tests were done on the following system:

- CPU: AMD Ryzen 5 5625U with Radeon Graphics
- CPU threads: 12
- GPU: AMD Radeon Graphics (gfx90c)
- Operating system: Ubuntu 24.04.4 LTS (WSL2) and Windows 11
- Compiler: G++ 13.3.0
- OpenMP version: 4.5
- AMD OpenCL driver: 3584.0

## 3. OpenMP Test

First, I tested the OpenMP version on my CPU using Ubuntu in WSL2.

I compiled the program with this command:

```bash
g++ -O3 -fopenmp -DOMP week-09/omp/main.cpp week-09/omp/OMPStream.cpp -o /tmp/babelstream_omp
```

I ran the benchmark with:

```bash
OMP_NUM_THREADS=12 /tmp/babelstream_omp -s 10000000 -n 20
```

These commands should be run from the main project folder.

For this test, I used 10,000,000 elements and 20 iterations. The precision was double and the total data size was 240 MB.

**Results:**

| Function | Bandwidth (MB/s) |
|---|---:|
| Copy | 11035.754 |
| Mul | 10705.364 |
| Add | 12200.104 |
| Triad | 12220.960 |
| Dot | 18902.236 |

The test finished without any validation errors.

## 4. OpenCL Test

Next, I tested the OpenCL version on my AMD integrated GPU.

The GPU was detected as `gfx90c`. I first tried to run OpenCL in WSL2, but the system could not detect an OpenCL platform. Because of this, I ran the test directly on Windows using the AMD OpenCL driver.

For this test, I used 10,000,000 elements and 20 iterations. The precision was double and the total data size was 240 MB.

**Results:**

| Function | Bandwidth (MB/s) |
|---|---:|
| Copy | 17734.820 |
| Mul | 17983.590 |
| Add | 18793.901 |
| Triad | 18911.486 |
| Dot | 21817.686 |

The GPU was detected correctly and all five operations were completed without validation errors.

## 5. CPU and GPU Comparison

I also made an additional comparison using BabelStream version 3.4. I ran OpenMP on the CPU and OpenCL on the GPU with the same number of elements and iterations.

| Function | CPU – OpenMP (MB/s) | GPU – OpenCL (MB/s) |
|---|---:|---:|
| Copy | 11391.120 | 17775.803 |
| Mul | 10741.270 | 17686.985 |
| Add | 12460.058 | 18742.679 |
| Triad | 12628.365 | 18694.355 |
| Dot | 19406.649 | 21830.784 |

The GPU had higher bandwidth in all five operations in this comparison.

## 6. Problems During Testing

The main problem was running OpenCL in WSL2. It could not find an OpenCL platform, even though my AMD GPU supports OpenCL in Windows.

I solved this by running the OpenCL test directly on Windows with the AMD driver.

The CPU test was run in WSL2, while the GPU test was run in Windows. This means that the tests were not done in exactly the same environment.

During the additional OpenMP test with BabelStream 3.4, a small validation difference appeared in the sum:

- Error: 3.56913e-08
- Computed sum: 8140.25631484072
- Expected sum: 8140.25631480503

I included this result because it appeared during the test.

## 7. How to Build and Run

The OpenMP version was compiled and tested in Ubuntu using WSL2. The OpenCL version was compiled and tested directly on Windows because WSL2 could not detect an OpenCL platform.

For OpenMP, I used the G++ compiler with OpenMP support.

For OpenCL, I used Microsoft Visual Studio C++ compiler and the AMD OpenCL driver.

Both tests used 10,000,000 elements and 20 iterations.

## 8. Conclusion

During this lab, I successfully tested BabelStream with OpenMP on my CPU and OpenCL on my AMD GPU.

In the additional comparison, the GPU had higher bandwidth in all five operations.

I also learned that software and drivers can affect where a program can be run.

## 9. GPU Usage in AI and Gaming

GPUs are used in both artificial intelligence (AI) and gaming because they can perform many calculations in parallel. However, the type of work they perform is different.

### GPUs in Artificial Intelligence

In AI, GPUs are mainly used to train and run machine learning models. They perform large numbers of mathematical operations, especially matrix multiplications. These operations are important when training neural networks and generating responses with large language models.

GPU memory (VRAM) is also important because it stores model parameters and other data needed during processing. More VRAM makes it possible to run larger AI models.

### GPUs in Gaming

In gaming, GPUs are used to render images and create the graphics we see on the screen. They process textures, lighting, shadows, visual effects and 3D objects. Modern GPUs also support ray tracing and AI-based technologies such as image upscaling.

### Similarities and Differences

Both AI and gaming use GPUs because they benefit from parallel processing and high computational performance.

The main difference is their purpose. AI workloads focus on mathematical calculations, processing large amounts of data and running neural networks. Gaming workloads focus on rendering images, maintaining high frame rates and providing smooth visual experiences.

Both applications benefit from powerful GPUs and fast memory, but AI often requires large amounts of VRAM to store models, while gaming performance is strongly influenced by graphics processing power and frame rate.

### Ollama Model and GPU Requirements

For this example, I selected **Qwen2.5:7b**, an AI language model available on Ollama. The model download size is approximately 4.7 GB. It can be used for text generation, answering questions, coding and other language tasks.

My computer has an AMD Ryzen 5 5625U processor with integrated AMD Radeon Graphics (gfx90c). I do not have a dedicated graphics card with its own VRAM. The integrated GPU shares system memory, so it does not have the same dedicated memory capacity and performance as a powerful discrete GPU.

As an example of a dedicated graphics card, the **NVIDIA GeForce RTX 5090** has 32 GB of GDDR7 VRAM. This is more than enough memory to run the Qwen2.5:7b model, including space for additional processing requirements. Its powerful GPU architecture also makes it suitable for AI workloads.

Therefore, the RTX 5090 would be able to run this model using GPU acceleration, while my integrated GPU is much more limited. The model could potentially run on my computer using the CPU, depending on available system memory, but GPU acceleration would depend on software and hardware support.

**References:**
- Ollama – Qwen2.5: https://ollama.com/library/qwen2.5
- NVIDIA – GeForce RTX 5090: https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/
