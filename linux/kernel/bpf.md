# BPF

## libbpf

- ebpf elf
  - `bpf/bpf_helpers.h` is the main header provided by libbpf
  - `clang -target bpf -g ...` compiles c to ebpf elf
  - functions are in custom elf sections
    - kernel `bpf_prog`s will be created for each section at load time
    - custom section names have special meanings
      - e.g., `SEC("tracepoint/gpu_mem/gpu_mem_total")` sets the type to
        `BPF_PROG_TYPE_TRACEPOINT` and attaches to `gpu_mem/gpu_mem_total` by
        default
  - static variables are in `.data`, `.bss`, `.rodata`, etc.
    - kernel `bpf_map`s will be created for each section at load time
s    - to access individual variables,
      - it is easier to have one variable per section
      - one way is to pack variables into a single struct
      - another way is to put each variable into a custom section like
        `.data.varN`
  - special static variables are in `.maps`
    - kernel `bpf_map`s will be created for each variable at load time
      - `-g` is required for introspection
    - each variable has a type, such as `BPF_MAP_TYPE_HASH` for hash table
- ebpf loading
  - `bpf/libbpf.h` is the main header provided by libbpf
  - `bpf_object__open_file` opens an ebpf elf
  - `bpf_object__load` parses and loads the elf into kernel
    - it parses elf sections and creates kernel `bpf_prog`s and `bpf_map`s
      automatically
    - static variable access
      - libbpf creates a `bpf_map` for each data section
      - clang generates a reloc for each access
      - libbpf applies each reloc to the bytecode to point to an offset in the
        map
  - `bpf_program__attach` attaches the program to the hook
    - this creates a kernel `bpf_link`
  - kernel bpf objects are refcounted by fds and are released automatically on
    process termination
- ebpf pinning
  - the loader can pin objects, to let objs outlive the loader process
    - `bpf_program__pin` pins a `bpf_prog`, which represents a function/bytecode
    - `bpf_map__pin` pins a `bpf_map`, which represents a static variable/section
    - `bpf_link__pin` pins a `bpf_link`, which represents a prog+hook
  - to access a pinned obj from another process,
    - use `bpf/bpf.h` uapi directly
      - no more `bpf/libbpf.h` helpers
    - `bpf_obj_get` opens a pinned obj
    - if the obj is a `bpf_map`,
      - `bpf_map_get_next_key` iterates the keys
      - `bpf_map_lookup_elem` reads the vals

## `bpf` syscall

- `bpf_map` ops
  - `bpf(BPF_MAP_CREATE)` creates a `bpf_map` (for a static variable or a elf data section)
    - `map_create_alloc` creates a map obj
      - `map->map_type` is the type
        - `BPF_MAP_TYPE_HASH` for hash table
        - `BPF_MAP_TYPE_ARRAY` for array
        - many more
    - `bpf_map_new_fd` allocs an anon inode for the obj and returns the fd
  - `bpf(BPF_MAP_GET_NEXT_KEY)` iterates a map key
  - `bpf(BPF_MAP_LOOKUP_ELEM)` reads a map val
- `bpf_prog` ops
  - `bpf(BPF_PROG_LOAD)` creates a `bpf_prog` (for a function)
    - `bpf_prog_alloc` allocs a prog obj
    - `find_prog_type` inits `prog->type`
      - `BPF_PROG_TYPE_TRACEPOINT` if to be attached to tracepoints
    - `copy_from_bpfptr` copies the bpf instructions to `prog->insns`
    - `bpf_prog_new_fd` allocs an anon inode for the obj and returns the fd
  - `bpf(BPF_PROG_ATTACH)` is legacy
    - use `bpf_link` to attach a prog to a hook instead
- `bpf_link` ops
  - `bpf(BPF_LINK_CREATE)` creates a `bpf_link` (to attach a prog to a hook)
    - for `BPF_PROG_TYPE_TRACEPOINT` prog,
      - `bpf_link_init` inits a `bpf_link` of type `BPF_LINK_TYPE_PERF_EVENT`
      - `bpf_link_prime` allocs an anon inode for the obj and returns the fd
      - `perf_event_set_bpf_prog` attaches the prog to the tracepoint
- generic obj ops
  - `bpf(BPF_OBJ_PIN)` pins an obj for `BPF_OBJ_GET` later
    - `bpf_fd_probe_obj` looks up the obj
    - `bpf_obj_do_pin`
      - `start_creating_user_path` creates dentry for the user-specified filename
      - `bpf_mkprog` allocs a bpffs inode for a prog
        - this adds a refcount and allows userspace to `BPF_OBJ_GET` the prog later
      - `bpf_mkmap` allocs a bpffs inode for a map
  - `bpf(BPF_OBJ_GET)` opens a pinned obj and returns the fd

## `/sys/fs/bpf`

- `bpf_init`
  - it creates empty `/sys/fs/bpf` dir
  - it registers `bpf_fs_type` that userspace can mount
- on mount, `bpf_get_tree -> bpf_fill_super`
  - it allocs the root inode
  - `populate_bpffs` is nop unless `CONFIG_BPF_PRELOAD`, which adds
    `maps.debug` and `progs.debug`
- inodes
  - `bpf_mkdir` allocs an inode for a dir
  - `bpf_symlink` allocs an inode for a symlink
  - `BPF_OBJ_PIN -> .. -> bpf_mkobj_ops` allocs an inode for a pinned obj
