# abstract

Overview of various replication protocols currently in the wild.

## general architecture of a replication protocol.

A replication protocol seeks to copy data between two remote nodes.
You can have master-slave replication, where data is copied in only one direction
(from the master to the slave), and master-master replication, where updates are moved in both directions.

master-master replication is more complicated because it usually necessary to
be able resolve conflicts in some way.

### handshake phase

Replication begins with a handshake phase,
where each node learns what pieces of the data the other node has.
This allows each node to avoid sending data that the other side already has,
and to detect whether the two nodes are already in sync.

### replication phase

Once it's known what data the otherside requires it's normally a simple manner of sending that data.
Some protocols (such as, bit torrent) are more complicated

## discussion of various approaches

### git

git tracks the entire history of changes to a file by saving snapshots of each version of each file,
and indexing them by their shasum. then, there is a "tree" object, which represents the state of the entire
repo, associating filenames with the hashes of their content.

the git handshake is fairly complicated, since git commits are stored as a linked list, and multiple branches
may diverge, there is no simple object that may be exchanged to show how relatively up to date two nodes are.

vaguely, git sends the current commits in reverse, until each node finds the "common ancestor" that
both nodes share, then, one node sends the missing commits to the other node.

Git works acceptably for code, but is not suitable for data, which needs to be tracked at a finer granularity than files.

### bittorrent

bittorrent replicates an entire file, which may be very large. The file content is identified as the hash of it's contents. The file cannot change once it's begun replicating, so it's not useful for data at all, except for static data dumps, or archives.

files are described my a `.torrent` file which contains metadata about the file, and describes how it's split into pieces. If two nodes have the same file, but split it up differently, then they cannot replicate.

The file is split into "pieces" and identified with a hash of the content.
in the handshake phase, bit torrent sends a handshake indicating the torrent file they are interested in,
and a bitmap indicating which pieces they already have.

(all the pieces are ordered, so if there are 1024 pieces, 
then bit torrent sends a bitmap 128 bytes long, where a bit is 1 if the node has that piece,
and 0 if it does not)

Then, once each end has the others bit map, they send requests to get particular sections of pieces.
bit torrent nodes attempt to share pieces in the most effective way, retrieving pieces that other node's
do not have so that they can be of the most benefit to other nodes, or at least, retriving pieces randomly,
so that it's most likely they will get pieces that other nodes do not have.

The most interesting aspect of bit torrent is that it's designed to replicate very with a very wide group of peers, and uses game theory to the nodes that will have the most mutually beneficial replication (i.e., they both want the same file)

### scuttlebutt

Scuttlebutt is optimised for a simple replication protocol.
every node has an id, and tracks updates with a monotonically increasing sequence numbers (can be sequence numbers or timestamps).

When handshaking, each node sends a "vector clock",
with is a hash of the most recent update received from each node.

Updates are sent in order per node. If updates are sent out of per-node order,
then that breaks the handshake protocol, and nodes will not replicate consistently.

### merkle trees

A Merkle builds a tree of hashes, first, each piece of data is hashed,
and then groups of hashes (with a common prefix) are hashed, and then those groups are hashed,
until you have a single 'top hash'.

when handshaking, if you compare the top hash, and they are the same, then the datasets are in sync.
if they are different - then you handshake the next level of hashes.

Merkle trees have some interesting properties. Since you are basically just merging sets of content
addressable items it's possible to use have multiple replicating sub sets that can partially overlap,
without resending data, or having multiple key sequences (as you would have to with scuttlebutt)

It's also possible to quickly group the dataset into various sized subsets,
just by selecting items that have shared prefixes. This property could be used to implement bittorrent style replication, where the data set is partially replicated from different peers in parallel.

The downside of merkle trees is that updates are not likely to arrive in order,
(or in an order!) so it's of limited use for real-time data.

### couchdb

I'm not very deep on couch db. Can any one help here?
