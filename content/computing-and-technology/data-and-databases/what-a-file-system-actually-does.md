# What a File System Actually Does

A storage drive, stripped of software, is a very long row of numbered blocks. Each block holds a fixed number of bytes, typically a few kilobytes, and the drive offers exactly two operations: read block number so-and-so, and write these bytes to block number so-and-so. There are no folders on it, no file names, no notion that a particular set of blocks belongs together as a photograph or a spreadsheet. Everything a person thinks of as "files" is an illusion constructed on top of that numbered row by a piece of software called a file system.

The illusion is so good that most people never think about it. Yet the decisions behind it, how to find a file's blocks, how to name things, how to survive a power cut halfway through a write, shape the performance and reliability of every computer. They are also a small-scale version of nearly every problem databases face, worked out under tighter constraints and in a place where mistakes can destroy everything at once.

## Names, Directories, and Inodes

The file system has to answer two questions for every file: where are its bytes, and what is it called. Many designs, including the long lineage of Unix file systems, answer them separately.

Each file is described by a small fixed-size record, called an inode in Unix tradition. The inode stores the file's size, its owner and permissions, timestamps for when it was created, modified, and last accessed, and, crucially, the locations of its data blocks. What the inode does not store is the file's name. Names live in directories, which are themselves just special files containing a list of entries, each pairing a name with an inode number.

This separation has consequences that are easy to observe. Renaming a file within the same file system is nearly instantaneous regardless of the file's size, because only the directory entry changes; no data moves. A single inode can have several names, in different directories, called hard links, and the file's data persists until the last name is removed and no running program still has it open. Opening a file by path means walking the directory tree one component at a time: look up the first directory, find the next name in it, fetch that inode, and so on until the target is reached. Operating systems cache these lookups aggressively because they happen constantly.

## Finding the Blocks

The early inode design stored a handful of direct pointers to data blocks, enough for small files, plus an indirect pointer to a block full of further pointers, a double-indirect pointer to a block of pointers to blocks of pointers, and so on. Small files, which are the majority on most systems, could be located immediately; large files paid for extra lookups. It was a compact and clever scheme for an era of small disks.

As files grew, listing every block individually became wasteful. Modern file systems usually describe a file's data as a list of extents, each extent being a starting block and a length. A large video that occupies a single contiguous run of blocks can be described by one extent rather than hundreds of thousands of pointers. This encourages the file system to allocate contiguous space when it can, which matters especially for spinning hard disks, where reading adjacent blocks is vastly faster than jumping around the platter.

The older FAT family, still used on many memory cards and USB sticks for its simplicity and wide compatibility, takes a different route. A single table holds one entry per cluster of blocks, and each entry names the next cluster in the file, forming a chain. Finding the tenth cluster of a file means following nine links. It is simple enough to implement in almost any device, which is why it has outlived many more sophisticated designs in removable storage.

Solid-state drives changed some of these priorities. Flash storage has no moving head, so the penalty for scattered blocks largely disappears, but it brings its own quirks: flash cannot be overwritten in place, only erased in large units, so the drive's own firmware remaps blocks behind the file system's back. File systems now tell the drive when blocks have been freed, through a command commonly called TRIM, so the firmware knows which data it no longer needs to preserve while shuffling pages around.

The file system must also track which blocks are free, typically with a bitmap holding one bit per block, and must choose where to place new data. Good allocators try to keep a file's blocks together, keep files in the same directory near each other, and leave room for files to grow, all while the disk fills up and space fragments into scattered gaps.

## The Crash in the Middle

Here lies the hardest problem. Creating a file, even a tiny one, requires several separate writes: allocate an inode and mark it used, write the data block and mark it used in the bitmap, update the inode to point at the block, add an entry to the directory. The drive performs these writes one at a time, possibly in an order the file system did not choose, since drives and operating systems reorder writes for efficiency. If the power fails partway through, the on-disk structures may contradict each other: a directory entry pointing at an inode that was never initialized, a block marked used that belongs to no file, a block owned by two files at once.

Early Unix systems coped with this by running a consistency checker, fsck, after every unclean shutdown. It scanned the entire disk, reconciled every inode, directory, and bitmap, and repaired what it could. As disks grew into hundreds of gigabytes and then terabytes, a full scan could take hours, an intolerable wait for a server rebooting after a power blip.

Journaling solved this by borrowing the database idea of a write-ahead log. Before changing its structures in place, the file system writes a description of the intended changes to a journal, a reserved area of the disk, and marks the entry complete. Only then does it apply the changes to their real locations. After a crash, recovery reads the journal and replays any complete entries, discarding incomplete ones. The structures end up consistent in seconds rather than hours. Many journaling file systems, by default, log only metadata changes, not file contents, which keeps the journal small but means a crash can leave a file containing old or garbage data even though the directory structure is intact. Full data journaling is available but costs roughly double the writes.

## Copy on Write

A different approach to the same problem gained prominence with ZFS, developed at Sun Microsystems in the mid-2000s, and later with Btrfs on Linux and APFS on Apple devices. These file systems never overwrite live data in place. A modification writes new blocks elsewhere, then writes new versions of the metadata blocks pointing to them, all the way up the tree to a root. The final step is a single atomic update that switches the root pointer from the old tree to the new one. Before that switch, the old version is intact. After it, the new version is complete. A crash at any point leaves one consistent version or the other.

Copy-on-write designs gain several features almost for free. A snapshot, a frozen view of the entire file system at a moment in time, is simply a decision to keep an old root and the blocks it references rather than reclaiming them. Checksums can be stored in each parent block for its children, so that silent corruption, bits flipped by failing hardware without any error report, is detected on read, and with redundant copies, repaired automatically. The cost is fragmentation, since rewriting the middle of a large file scatters its blocks, and more complex space accounting.

## The Lie of the Completed Write

One last subtlety catches application programmers again and again. When a program writes to a file and the call returns successfully, the data has very likely not reached the disk. It sits in the operating system's page cache, in memory, to be written later in a batch. This is enormously good for performance and entirely invisible until the power fails. A program that needs its data to survive a crash must explicitly request that it be flushed, with a call such as fsync, and must often flush the containing directory as well so that a newly created file's name is durable too.

Getting this right is notoriously difficult. Researchers who have studied how real applications and even some databases handle crash consistency have found widespread mistakes, from missing flushes to incorrect assumptions about which operations the file system performs atomically. A common safe idiom, writing a complete new version to a temporary file, flushing it, and then renaming it over the old one, works because rename is atomic on most file systems, but even it requires careful attention to flushing.

Beneath every saved document, then, sits an elaborate negotiation between speed and safety, between the convenient fiction of named files and the blunt reality of numbered blocks. The fiction holds so well that its occasional failures come as a shock. That is the measure of how much careful engineering goes into maintaining it.
