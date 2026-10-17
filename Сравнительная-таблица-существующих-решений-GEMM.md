| Решение | API | какие GPU | Сильные стороны | Проблемы |
| --- | --- | --- | --- | --- |
| Adept | Vulkan | поддерживающие Vulkan | поддерживающие Vulkan | хочется быстрее |
| [ggml-vulkan (llama.cpp)](https://github.com/ggml-org/llama.cpp/pull/10597) | Vulkan | поддерживающие Vulkan | Самая оптимизированная открытая реализация: тайлинг, векторные загрузки, split-K, INT8 и квантованные форматы | Ядро не отделить от ggml: типы, деквантизация, генератор шейдеров. coopmat2 только у NVIDIA |
| [ExecuTorch Vulkan](https://github.com/pytorch/executorch/pull/18726) | Vulkan | в основном мобильные и десктоп | Ориентирован на мобильные GPU, есть INT8, coopmat и готовый стенд matmul\_benchmark | рантайм свой |
| [ncnn](https://huggingface.co/camenduru/ncnn/blob/main/src/layer/vulkan/gemm_vulkan.h) - если рассматривать запуск на мобильных устройствах | Vulkan | в основном мобильные и десктоп | Сильная оптимизация под мобильные GPU, INT8, coopmat | Встроен в Layer API ncnn, отдельно GEMM не вызвать |
| cuBLAS / [CUTLASS](https://github.com/NVIDIA/cutlass/blob/master/media/docs/profiler.md) | CUDA | NVIDIA | Потолок производительности на NVIDIA | Работает только на NVIDIA, cuBLAS не опенсурс |
| [CLBlast](https://github.com/CNugteren/CLBlast) | OpenCL | Любые с OpenCL | Один код на всех вендорах, автотюнер, FP16; ядра можно запустить на Vulkan через [clspv](https://github.com/google/clspv) | OpenCL поддерживается не везде + тяжелая зависимость; tensor cores не использует |
| [cubek-matmul (CubeCL, Burn)](https://docs.rs/cubek-matmul/latest/) | Rust DSL | NVIDIA, AMD, Intel, Apple | библиотека общего назначения, автотюнинг, несколько алгоритмов | Rust-стек, свой рантайм; ядра нельзя взять как GLSL. Можно только посмотреть как сделано :) |

Можно рассмотреть [vk_cooperative_matrix_perf](https://github.com/jeffbolznv/vk_cooperative_matrix_perf/tree/master/shaders) - я так понимаю это бенчмарк для сравнения производительности с расширением VK_KHR_cooperative_matrix.

Также есть различные реализации под AMD или Intel карты / Triton-ядра, но я посчитал, что это экзотика и не рассматривал в сравнении.