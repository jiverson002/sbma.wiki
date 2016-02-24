# Results
A compilation of performance results for various version of [[SBMA|Home]] on a variety of applications.

## Releases
### 0.2.5
> Bugfix release. Also introduced new command line interface.

### 0.2.4
> Changed default state of allocated memory from resident to evicted and stopped tracking book-keeping memory. Together, these ensure that memory allocations are non-blocking.

### 0.2.3
> Removed constraint that aggregate resident memory of running processes must be less than total available system memory.

### 0.1.7
> Initial release.

## Application runtimes
All results are the average application runtimes (in minutes) for the most recent release with the indicated sub-version (git commit in parentheses). For a given application, the number of BDMPI slaves is fixed and the results for different numbers of running slaves are presented when applicable. Results are reported for each application under the four different memory exchange strategies. Here, nr=* represents BDMPI run with nr=7 or nr=ns, whichever is less. In this case, nr=7 was chosen because the CPU used for testing had four hyper-threaded cores, for a total of eight _simultaneously_ running processes. Since the BDMPI master occupies one process, the maximum number of running slaves is set to a maximum of seven to occupy the remaining available processes. The _none_ column for each application indicates an execution where the standard C library dynamic memory allocation was used in place of the [[SBMA|Home]] library within the BDMPI runtime. The _vanilla_ row represents applications run using standard MPI with the number of processes indicated in the _-nr_ column.

# What do runtimes consist of?
**TODO** Remove I/O time from runtimes

The runtimes are generally reported by the applications themselves and thus, their meaning may differ between applications. The following table is a summary of the components which constitute runtime for each of the applications. _App I/O_ indicates that application I/O is included in the reported runtime. _Preproc_ indicates that the reported runtimes includes preprocessing computation. _Iters_ indicates that the application is iterative in nature and specifies the number of iterations computed.

```
|           |  ParMetis-4.0.3  |  PageRank  |  SPLATT  |
|-----------+------------------------------------------|
|  App I/O  |  Yes             |  Yes       |  Yes     |
|  Preproc  |  No              |  No        |  Yes     |
|  Iters    |  N/A             |  5         |  5       |
```