# DRM Buddy

## Overview

- it is an address space allocator for vram
- `gpu_buddy_init` inits a `gpu_buddy` for vram
  - `size` is the size of vram
  - `chunk_size` is the min alloc size, which is usually the vram page size
  - `mm->roots` is an array of `gpu_buddy_block`
    - when size is power-of-two, such as 16GB, `mm->roots[0]` covers the
      entire vram
    - when size is say 24GB, `mm->roots[0]` covers the first 16GB and
      `mm->roots[1]` covers the remaining 8GB
  - `mm->free_tree` is an array of `rb_root`
    - `__mark_free` adds a free block to `mm->free_tree[order]`
- `gpu_buddy_alloc_blocks` allocs the specified size
  - it returns multiple power-of-two blocks that may or may not reside in a
    single contiguous range
    - `GPU_BUDDY_CONTIGUOUS_ALLOCATION` requests a single contiguous range
  - there is a loop calling `__gpu_buddy_alloc_blocks` to alloc a single block
    each time
    - `alloc_from_freetree` is the normal path and allocs from `mm->free_tree`
      - it finds the first block equal to or larger than the specified order
        from `mm->free_tree`
      - `split_block` splits the block until reaching a child block with the
        exact order
        - a block is splitted into `block->left` and `block->right`
        - `mark_split` transitions the block from `FREE` to `SPLIT`
        - `__mark_free` adds left/right to free tree
    - `mark_allocated` transitions the block from `FREE` to `ALLOCATED`
- `gpu_buddy_free_list` frees the specified blocks
  - it calls `__gpu_buddy_free_block_internal` on each block
    - if the "buddy" of the block is also free,
      - remember that `split_block` splits a block into left/right
      - the left and the right are buddies of each other
      - if the buddy is free, we can undo `split_block` and merge them
    - `__mark_free` transitions the block from `ALLOCATED` to `FREE`
