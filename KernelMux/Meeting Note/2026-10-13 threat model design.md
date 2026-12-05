---
date: 2026-10-13
notion_title: "Oct 13"
source: https://app.notion.com/p/3f8f609fc8b680aaae5dedc8a9f795e7
tags: [meeting]
---

need to understand what I am giving up, in terms of the unlock the serealizaition of the lock;

threat model; what types of contention are you worrying about and not worrying about; super critical

simple solution: put them on different streams

## thread model 1:

single tenant on a single GPU; nothing else at all; power cycling is needed

### one level more relaxed, 
power cycling is not needed; drivers and cuda at the runtime are stateless;

### one level beyond, 
I can have things in memory, but no other things running;

### parent level: 
combine the estimation testing with the current testing, assumption is the approximation is correct;

one approximation is MIG apporximation, I run things, the performance would scale

another approximation is I can quantize the memory and compute boundness, and I can run compute bound stuff with the memory boudn things;

principleness: whether the thing can give me the correct answer or not;

is there a way to cap the performance and then guarantee they will not comptete

what we will do: if we do the slowdown at the instruction level;

can we interleave the warp?

some feature that the GPU context switch by itself if there are multiple processes

move the computation intensity curve if I use the MIG;

build a interploation model

memory copy at the same time;

how does it interact with CUDA graph;
