# Android servicemanager

## servicemanager

- the binder context manager.  With ((void*)0) as its id.
- provide services, which are (string16, object) pairs
- transaction is IPC over binder
- binder_txn is payload of BR_TRANSACTION and BR_REPLY: target, cookie, code, flags, blah
- binder_io: helper for parsing the data
- binder_send_reply BC_FREE_BUFFERs the tranaction data first and BC_REPLY a reply
- for each newly added service, servicemanager
  store the (string16, object) in a list
  BC_ACQUIRE object's pointer
  BC_REQUEST_DEATH_NOTIFICATION the object's pointer
