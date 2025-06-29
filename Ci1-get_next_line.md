# Learnings and notes - short

# Filedescriptors

1. The number of open files that a *single process* for an *unprevelidged user*
  usually has is `1024` (softlimit) for most Linux Distros.
  The user can raise this **softlimit** usually to the **hardlimit** of at most
  `4096` open files. A theoretical boundary is
  (theoretical) max. number of *file-handles* in Linux systems.

# Learnings and notes - more detailed

1.
    * `ulimit -a` gives amongst others the number of open files that a user can
      currently have, cf. `man bash` and search for `ulimit` there.
    * On many Linux Distros it seems to the be **softlimit** of
      `1024` possible open files *per process* for an *unprevelidged user*,
    * The **hardlimit** *per process* for an *unpreveliged user* seems to be
      `4096`. (This is to where the user is allowed to raise its softlimit
      without root rights, cf. `ulimit -Hn`)
    * On high-performance servers these limits seem to be often set up to
      20,000 - 50,000 for processes like databases or webservers.
    * A *file-handle* is unique, but different file descriptors might refer to
      the same files-handle.
    * The (theoretical) max. number of file handles is stored in
      `/proc/sys/fs/file-max`.
      On a 42 Campus computer it is currently

      ```math
      2^{63} - 1 = 9.223.372.036.854.775.807
      ```

2. No additional details

# Collection of open questions
