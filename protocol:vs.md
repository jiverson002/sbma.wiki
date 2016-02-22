# Valid State (VS) Protocol
**Valid State (VS) Protocol** is a protocol implemented in the [[SBMA|Home]] runtime to ensure that participating processes do not invalidate the state of the [[SBMA|Home]] runtime. In this case, a _valid_ runtime state indicates that all processes participating in a single instantiation of the [[SBMA|Home]] runtime have a consistent picture of the state of the runtime and that the said state is an accurate depiction of the state of the system resources. The [[SBMA|Home]] runtime state includes things like: aggregate resident memory, per process resident memory, per process status flags, etc.

## Protocol

## Implementation details

### Runtime state
As of version 0.2.x of the [[SBMA|Home]] library, the runtime state is monitored using two-nested structs.
```
struct {
  pthread_mutex_t lock; /*!< mutex guarding vmm struct */
  
  struct {
    int n_procs;     /*!< number of processes in coordination */
    int id;          /*!< unique id of process amoung the n_procs */
    
    sem_t * lock;    /*!< pointer to shared memory mutex guarding ipc struct */

    size_t  * smem;  /*!< pointer to aggregate resident memory scalar */
    int     * pid;   /*!< per process system id array */
    size_t  * pmem;  /*!< per process resident memory array */
    uint8_t * flags; /*!< per process status flags array */
  } ipc;
} vmm;
```

Here, `vmm.ipc.n_procs` is simply the number of processes participating in a single unique instantiation of the [[SBMA|Home]] runtime and `vmm.ipc.id` is a unique id assigned to each participating process at the time that the [[SBMA|Home]] runtime is initialized.

In this case, the `vmm.lock` is used to serialize access to the vmm struct between threads of the same process and as such, must be locked/unlocked each time that a read/write access to the ipc struct is requested. The `vmm.ipc.lock` is a shared memory semaphore used to serialize access to the ipc struct between the `vmm.ipc.n_procs` processes of the [[SBMA|Home]] runtime; thus, it must also be locked/unlocked each time read access to the ipc struct is requested. Since write access is only allowed if a process is writing to its own entries in the runtime state, access to the elements of `vmm.ipc.pid`, `vmm.ipc.pmem`, and `vmm.ipc.flags` which are associated with the process itself do not require the `vmm.ipc.lock` to be locked/unlocked. In other words an access of the flavor, `vmm.ipc.pmem[vmm.ipc.id] += value`, does not require that `vmm.ipc.lock` be locked/unlocked. Additionally, any function requiring read access to such an entry in the runtime state will either succeed despite a temporary inconsistency (due to simultaneous read/write by different processes) or fail, but will subsequently retry.