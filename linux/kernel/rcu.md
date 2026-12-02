# Kernel RCU

## RCU

- read, copy, and update!
- conceptually simple
  - an RCU-protected pointer, which is a regular pointer, points to an object
  - reader can save the RCU-protected pointer in a local variable lock-free,
    and access the object using the local variable
  - writer can update the RCU-protected pointer
  - this is nothing special because updating a pointer is atomic; reader gets
    either the old pointer or the new pointer
  - the key is to keep the old object alive until all readers getting the
    older pointer are done with it
- basic usage
  - reader
    - `rcu_read_lock` enters read-side critical section
      - in simplest form, it calls `preempt_disable` to disable preemption
      - with preemption disabled, sleeping is disallowed from this point on
    - `rcu_dereference` retrieves the RCU-protected pointer
      - it calls `READ_ONCE` to return the pointer, with lockdep check
    - `rcu_read_unlock` leaves read-side critical section
      - in simplest form, it calls `preempt_enable` to enable preemption
  - writer
    - `rcu_assign_pointer` updates the RCU-protected pointer
      - it calls `smp_store_release` to update the pointer
        - the release semantic ensures updates to object fields happens-before
          the pointer update
    - `synchronize_rcu` waits until all readers leaves critical sections
      - `start_poll_synchronize_rcu` wakes `rcu_gp_kthread`
      - `wait_for_completion` waits for completion
      - `rcu_gp_kthread` high-level overview
        - `rcu_gp_init` inits `rnp->qsmask`, which is bitmask of online cpus
        - `rcu_gp_fqs_loop` waits until `rnp->qsmask` is 0
          - because preemption is disabled in critical section, the
            implication is that all online cpus have left critical sections
            and gone through context switches to clear their bits
          - `__schedule -> rcu_note_context_switch`
            - `rcu_qs` merely clears `rcu_data.cpu_no_qs.b.norm`
          - `tick_nohz_handler -> tick_sched_handle -> update_process_times -> rcu_sched_clock_irq`
            - `rcu_pending` returns 1 because `rcu_data.cpu_no_qs.b.norm` is cleared
            - `invoke_rcu_core -> raise_softirq` raises softirq
          - `rcu_core_si -> rcu_core -> rcu_check_quiescent_state -> rcu_report_qs_rdp -> rcu_report_qs_rnp`
            - it clears the bit in `rnp->qsmask`
    - the old object can be safely freed
      - because all readers potentially accessing the old object have left
        critical sections
- other usages
  - reader
    - `guard(rcu)()` can replace manual read lock/unlock
    - `list_for_each_rcu` is list travesal with `rcu_dereference`
  - writer
    - `RCU_INIT_POINTER` is cheaper than `rcu_assign_pointer`
      - it calls `WRITE_ONCE` instead of `smp_store_release`, thus no ordering
        guarantee
    - `rcu_replace_pointer` updates and returns the old object
      - it calls `rcu_dereference_protected` followed by `rcu_assign_pointer`
      - it expects an external lock to make the two calls atomic
    - `unrcu_pointer(xchg(ptr, RCU_INITIALIZER(obj)))`
      - `RCU_INITIALIZER` is nop except for adding `__rcu` annotation
      - `unrcu_pointer` is nop except for removing `__rcu` annotation
      - `xchg` is atomic and full barrier
      - in other word, this pattern is atomic version of `rcu_replace_pointer`
    - `list_add_rcu` is `list_add` with `rcu_assign_pointer`
    - `rcu_access_pointer` retrieves the pointer value for comparison
      - it calls `READ_ONCE` just like `rcu_dereference`, but without lockdep
        check
      - no read lock/unlock needed, but the returned pointer is for comparison
        and must not be dereferenced
    - `rcu_dereference_protected` is cheapter than `rcu_dereference`
      - it returns the pointer directly without `READ_ONCE`
      - no read lock/unlock needed, but it expects an external lock
    - `kfree_rcu` can replace `synchronize_rcu` followed by `kfree`
      - the object must embed a `rcu_head`
      - the object is added to per-cpu `krcp->head` to be freed later in batches
    - `call_rcu` can replace `synchronize_rcu` followed by custom cb
      - the object must embed a `rcu_head`
      - the object is added to per-cpu `rdp->cblist` to be freed later in batches
    - `rcu_barrier` waits for pending `call_rcu`
      - this is called before module unload, when the cb is defined in the
        module

## SRCU

- srcu stands for sleepable rcu
  - `rcu_read_{lock,unlock}` must obey the same rules as `spin_{lock,unlock}`,
    where blocking and sleeping are prohibited
