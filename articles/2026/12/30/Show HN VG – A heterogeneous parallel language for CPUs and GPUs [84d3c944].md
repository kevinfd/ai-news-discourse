---
id: "84d3c944d6fb9d0e"
title: "Show HN: VG – A heterogeneous parallel language for CPUs and GPUs"
url: "https://github.com/Kaiyao-Ge/vg-api"
link: "https://github.com/Kaiyao-Ge/vg-api"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-30T02:00:08Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["virtualkyrie"]
language: "en"
summary: "Hi HN, I'm developing a new programming language called VG, which I hope it allows user to comfortably writing both CPU and GPU codes. At very begining I was just tormented by CG homework, because I really don't like the way GL pass data between CPU and GPU. I want a language which can pass data by argument, and easily enough to use, at least easier than vulkan. I really think exiting GPU…"
tags: []
orgs: ["OpenAI", "Apple", "Nvidia"]
topics: ["chips & infrastructure", "models & research", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 1012
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51113247"
score: 15
comments: 0
community: "Hacker News"
---

# Show HN: VG – A heterogeneous parallel language for CPUs and GPUs

GitHub · virtualkyrie · 2026-12-30

vg-promo-v5.mp4
中文 · Quick start · Examples · Tutorial · VS Code · Online docs
VG is an experimental language for heterogeneous parallel programming on CPUs and GPUs. Use cpu functions to coordinate work and gpu functions to iterate over matrix elements, grid cells or fragments with the same parallel for syntax. The compiler builds an execution plan from each function’s reads and writes, and the runtime manages storage, transfers and synchronization.
GPT-2 validation loss over 1,000 steps · 5.55 → 2.13 nats per byte
Full-size chart · CSV · Comparison with PyTorch and llm.c
We trained the main configuration on Tiny Shakespeare from fixed initial weights in one local run (VG 149ac7f, Vulkan, RTX 5070). We measured validation loss every 100 steps, including step 0. The first and last of the 11 readings were 5.54889 and 2.13136 nats per byte. This small model still repeats words when generating text.
To reproduce this run, build VG at revision 149ac7f with Vulkan support. The input preparation script is in the source repository. From the repository root, use PowerShell and Python with NumPy and PyTorch to download Tiny Shakespeare and llm.c sources and generate the fixed weights. Skip this step if you already have the same inputs.
python -B tests/ports/gpt/prepare.py --fetch
Once the inputs are ready, start training. To keep an existing checkpoint, change the output path build/stage27/chart.f32 first.
.\vg run examples/compute/gpt/main.vg --target vulkan --out build/stage27/bin/chart -- `
    train main 1000 build/stage27/upstream/input.txt `
    build/stage27/chart.f32 build/stage27/main/init.f32
- Windows or Linux x86-64 — Download v0.3.0, unpack it and open a terminal in vg.
- Apple silicon with macOS 26 or later — Install the prerequisites. From the repository root on main, run sh cmake/macos.sh and then cd build/macos/vg.
On Linux and macOS, use ./vg in place of .\vg.
.\vg run examples/compute/arrays.vg --target native
This prints 84 without a GPU. Omit --target native to run the same calculation on a Vulkan 1.3 device. With Vulkan, you can also try these interactive examples. Press Esc to quit.
.\vg run examples/simulation/fluid/viewer.vg
.\vg run examples/simulation/flow/main.vg
.\vg run examples/graphics/tide/main.vg
To try GPT-2 on the CPU, train for one step on the included performance guide. The command prints validation loss before and after the update and replaces any existing gpt-demo.f32 in the current folder.
.\vg run examples/compute/gpt/main.vg --target native -- train main 1 docs/performance.md gpt-demo.f32
Save this program as twice.vg. Run .\vg run twice.vg for Vulkan or .\vg run twice.vg --target native for the CPU.
gpu void twice(Array<int>& a) {
    parallel for (int i : range(a.length())) a[i] *= 2;
}
cpu void main() {
    Array<int> a(100);
    a[42] = 42;
    twice(&a);
    print(a[42]);
}84
&a lets twice modify the array. On Vulkan, twice can return while the GPU is still working. Reading a[42] makes the CPU wait if needed. VG handles transfers and barriers.
These three loops come from the examples above. What changes is the set of items each loop visits.
GPT-2 linear layer. w stores weights and biases for multiple layers, and l selects the layer. Each iteration calculates one output channel o at one position n. It starts with the bias and adds a dot product.
parallel for (int n, int o : range(y.length(1),y.length(2))) {
    int O = y.length(2);
    int I = x.length(2);
    float s = w[at+(y.length(0)*I+l)*O+o];
    for (int i=0; i<I; ++i) s += x[l,n,i]*w[at+(l*O+o)*I+i];
    y[l,n,o] = s;
}
Fluid pressure. Each cell reads the pressures its neighbors had at the start of the loop. VG keeps the new values separate even though the source uses just one pressure array.
parallel for (int y, int x : range(p.length(0),p.length(1))) {
    Cell n = grid[y,x];
    p[y,x] = 0.25*(p[y,n.l]+p[y,n.r]+p[n.b,x]+p[n.t,x]-rhs[y,x]);
}
Particle rendering. The simulation calls drift(&motes) and passes the updated array to drawMotes without reading it back to the CPU. The GPU rasterizes one quad per particle. Each fragment adds light to the scene.
parallel for (auto f : instances(quad, motes, facing, shine, target(scene, in z))) {
    float w = max(1.0 - dot(f.at,f.at), 0);
    f.add(f.light*w*w);
}
vg check checks each entry point without running it. Add --plan to see the compiler’s decisions as JSON.
.\vg check examples/simulation/thermal
.\vg check examples/compute/pressure.vg --plan
The first command checks main.vg and viewer.vg separately. In the second report, find relax. Look for these optimizations in the example plans.
How programs are compiled connects plan entries to source lines. The native scheduler can split rows across CPU threads. See the historical CUDA and C++ Vulkan comparisons for the tested builds and hardware, or benchmark your own build.
- Install vg-language.vsix for VS Code and set vg.executable to the compiler's absolute path in a trusted workspace. The extension starts vg lsp for diagnostics, completion and navigation.
- Follow the installation guide and tutorial, explore compute and graphics, or look up a library function or diagnostic.
- Use vg build to create a standalone program. To call VG from C++, vg_add_module generates a C++ interface. VG can also call C and C++ functions.
- See the programming model, platform limits, release notes, language specification, internals and build and test instructions.
VG’s syntax and rules may change. Windows and Linux builds require x86-64. The macOS developer preview requires Apple silicon and macOS 26 or later.
The native target supports compute only. Its gpu functions cannot use vectors or matrices. The vulkan target supports compute and raster graphics. VG has 32-bit int and float, float vectors and 4×4 float matrices. There is no debugger or package manager yet.
VG uses the MIT License. The following components retain their own licenses.
- examples/compute/cuda-samples is adapted from the NVIDIA CUDA Samples.
- examples/compute/micrograd is adapted from micrograd by Andrej Karpathy.
- examples/compute/gpt follows llm.c by Andrej Karpathy.
- examples/simulation/fluid is ported from WebGL Fluid Simulation by Pavel Dobryakov.
- Windows and Linux builds use LLVM 22.1.8 for CPU code. Windows links with LLD and Linux with mold. Their licenses are in llvm/licenses/.
- The compiler archives also contain libpng, zlib and Vulkan-Hpp, and the Windows archive also contains the MinGW-w64 runtime. Their licenses are in the folder licenses/ of the package.
- assets/coffee.png is a photograph by Rachel Michetti, taken from scikit-image and released under CC0.
