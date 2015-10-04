#The BPF system call API, version 14
As with previous versions, the BPF functionality is accessed by way of a single multiplexor system call, but that call has changed significantly:

###   #include\<linux/bpf.h\>
###   int bpf(int cmd, union bpf_attr *attr, unsigned int size);

The _**key change**_, made following a suggestion from Ingo Molnar, is to _**create a single large union type**_ holding all of the possible parameter types _**for the various operations supported by bpf()**_. How that union is used depends on the specific command given to the system call.

_**Most of the operations**_ in the current patch set are concerned with _**the management of maps**_ arrays of data that can be _**shared between a BPF program and user space**_. The process starts with the creation of a map, done with the _**BPF_MAP_CREATE command**_. With this command, the system call expects the relevant information to be in this member of the bpf_attr union:

###    struct { /* anonymous struct used by BPF_MAP_CREATE command */
	__u32             map_type;
	__u32             key_size;    /* size of key in bytes */
	__u32             value_size;  /* size of value in bytes */
	__u32             max_entries; /* max number of entries in a map */
###    };

The map_type field describes the type of the map. The plan is to have a wide range of types, including hashed arrays, ordinary arrays, bloom filters, and radix trees. The current implementation claims to only support the hash type, but even that implementation is missing from the actual submission. The key_size and value_size parameters tell the code how large the keys and associated values will be, while max_entries puts an upper bound on the number of items that can be stored in a map.

When a call is made to bpf() to _**create a map, everything in the bpf_attr union beyond the above structure must be set to zero**_, and _**size should be the size of the union as a whole.**_ These rules, which apply to all bpf() operations, are enforced in the code; the purpose is to allow the addition of more information to this union to support future enhancements to BPF functionality. If new fields are added, newer applications can provide the needed information. Older applications, instead, will have to pass zeroes in those fields, so the right thing will happen.

Upon successful creation of a map, the _**return value **_from bpf() will be an _**open file descriptor**_ which can be used to refer to that _**map**_.

There is a set of commands to operate on _**individual entries in a map**_; they all use this structure within the bpf_attr union:

###    struct { /* anonymous struct used by BPF_MAP_*_ELEM commands */
	__u32             map_fd;
	__aligned_u64     key;
	union {
	    __aligned_u64 value;
	    __aligned_u64 next_key;
	};
###    };

_**For all operations**_, _**map_fd**_ is the file descriptor _**referring**_ to the map to be used, and key is a pointer to the key of interest. _**To store an item in the map**_, the _**BPF_MAP_UPDATE_ELEM**_ command should be used; in this case, value should be a pointer to the data to be stored. _**To look up an item, use BPF_MAP_LOOKUP_ELEM;**_ if the item is present in the map, its value will be stored in the location pointed to by value. Items can be deleted with _**BPF_MAP_DELETE_ELEM**_.

_**Iterating **_through a map is done with _**BPF_MAP_GET_NEXT_KEY**_; it will return the next key following the provided key. The meaning of "next" is dependent on the type of the map. Should the given key not be found in the map, next_key will be set to the first key in the map, so a typical iteration is likely to be started by calling BPF_MAP_GET_NEXT_KEY with a nonsense key.

Note that there is no command to delete a map. Instead, the program that created the map need only close the associated file descriptor; when all descriptors are closed and _**no loaded BPF programs**_ reference the map, _**it will be deleted**_.

_**Loading a BPF program into the kernel**_ is accomplished with the _**BPF_PROG_LOAD command**_. The relevant structure in this case is:

###    struct { /* anonymous struct used by BPF_PROG_LOAD command */
	__u32         prog_type;
	__u32         insn_cnt;
	__aligned_u64 insns;     /* 'const struct bpf_insn *' */
	__aligned_u64 license;   /* 'const char *' */
	__u32         log_level; /* verbosity level of eBPF verifier */
	__u32         log_size;  /* size of user buffer */
	__aligned_u64 log_buf;   /* user supplied 'char *' buffer */
###    };

Here, prog_type describes the context in which a program is expected to be used; it controls which data and helper functions will be available to the program when it runs. BPF_PROG_TYPE_SOCKET is used for programs that will be attached to sockets, while BPF_PROG_TYPE_TRACING is for tracing filters. The size of the program (in instructions) is provided in insn_cnt, while insns points to the program itself. The license field points to a description of the license for the program; it may be used in the future to restrict some functionality to GPL-compatible programs.

All programs must pass the BPF verifier as part of the loading process. This verifier is meant to ensure that the program cannot do harm to the system as a whole. It will prevent accesses to arbitrary data, disallow programs that have loops, and more. Should a developer want to know why the verifier is rejecting a program, they can set up a logging buffer of length log_size, pointed to by log_buf. Actually turning on logging is done by setting log_level to a non-zero value.

Note that the "fixup" array found in early versions of the patch set is no longer present. That array indicated the instructions referring to BPF map file descriptors; said instructions were fixed to use internal pointers by the verifier. Current versions of the patch set, instead, define new BPF instructions for map access. The verifier can recognize those instructions directly, so user space is no longer required to point them out.

Original link : [URL-APIv4](https://lwn.net/Articles/612878/)