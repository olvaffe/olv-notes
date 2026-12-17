# BPF

## Userspace

- `clang -target bpf ...` compiles a bpf program
- `bpf(BPF_MAP_CREATE)` creates a `bpf_map` for `.data` of the program
  - `map_create_alloc` creates a map obj
    - `map->map_type` is the type
      - `BPF_MAP_TYPE_HASH` for hash table
      - `BPF_MAP_TYPE_ARRAY` for array
      - many more
  - `bpf_map_new_fd` allocs an anon inode for the obj and returns the fd
- `bpf(BPF_PROG_LOAD)` creates a `bpf_prog` for `.text` of the program
  - `bpf_prog_alloc` allocs a prog obj
  - `copy_from_bpfptr` copies the bpf instructions to `prog->insns`
  - `bpf_prog_new_fd` allocs an anon inode for the obj and returns the fd
- `bpf(BPF_OBJ_PIN)` pins an obj for `BPF_OBJ_GET` later
  - `bpf_fd_probe_obj` looks up the obj
  - `bpf_obj_do_pin`
    - `start_creating_user_path` creates dentry for the user-specified filename
    - `bpf_mkprog` allocs a bpffs inode for a prog
      - this adds a refcount and allows userspace to `BPF_OBJ_GET` the prog later
    - `bpf_mkmap` allocs a bpffs inode for a map
- `bpf(BPF_OBJ_GET)` opens a pinned obj and returns the fd
- the program can be attached to a hook, to run it when the hook fires
  - e.g., `perf_event_open` opens a tracepoint
  - `PERF_EVENT_IOC_SET_BPF` attaches the prog to the tracepoint
- if the program has a `.data` and writes to it, another tool can
  `BPF_OBJ_GET` the pinned `bpf_map` and read the contents
  - `bpf(BPF_MAP_GET_NEXT_KEY)` and `bpf(BPF_MAP_GET_NEXT_KEY)` iterates the
    map keys
  - `bpf(BPF_MAP_LOOKUP_ELEM)` reads the val

## `/sys/fs/bpf`

- `bpf_init`
  - it creates empty `/sys/fs/bpf` dir
  - it registers `bpf_fs_type` that userspace can mount
- on mount, `bpf_get_tree -> bpf_fill_super`
  - it allocs the root inode
  - `populate_bpffs` is nop unless `CONFIG_BPF_PRELOAD`, which adds
    `maps.debug` and `progs.debug`
