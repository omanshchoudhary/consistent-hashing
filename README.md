# Consistent Hashing

Maps keys to nodes so that adding or removing a node moves only its share of keys, instead of remapping everything. The demo prints three reports over 100,000 keys.

- **Hash:** FNV-1a followed by a SplitMix64 finalizer. FNV-1a alone has weak avalanche; the finalizer helps spread points around the ring.
- **Ring:** `map<uint64_t, string>` from hash point to node. Lookup uses `lower_bound` to find the next clockwise point, wrapping to the first point when needed.
- **Virtual nodes:** Each physical node occupies `vnodes` points, placed by hashing `name + "$" + index`. More points generally improve load distribution.

## Build and run

Requires a C++17 compiler and GNU Make.

```bash
make && ./ring
```

Use `make clean` to remove the generated executable.

## Reports

The executable uses deterministic generated keys to report node-removal movement, load distribution, and the movement caused by adding a node.

```console
removing node B from a 3 node ring
  keys that moved off B        29815
  keys that moved off A or C       0  (want 0)
  OK
```

Removing a node moves only its own keys; none of the keys on the other nodes move.

```console
distribution, 10 nodes / 100000 keys
  vnodes=  1  stddev= 7209.5 ( 72.1%)  min= 1149  max=23709
  vnodes= 10  stddev= 3368.1 ( 33.7%)  min= 5739  max=18423
  vnodes=100  stddev= 1227.2 ( 12.3%)  min= 8084  max=12748
  vnodes=500  stddev=  422.6 (  4.2%)  min= 9187  max=10700
```

Load imbalance falls as the number of virtual nodes grows.

```console
adding a 6th node to 5
  consistent hashing   18062 / 100000  (18.1%)   theory 1/6 = 16.7%
  hash(key) % N        83509 / 100000  (83.5%)
```

This shows how consistent hashing reduces movement when the node set changes.

## Using the ring

`Ring` is implemented in `src/ring.h`:

```cpp
#include "ring.h"

Ring ring;
ring.addNode("node-a", 150);
ring.addNode("node-b", 150);

std::string owner = ring.getNode("user:123");
ring.removeNode("node-a");
```

`getNode` returns an empty string when the ring has no nodes. This is an educational implementation; it does not provide networking, persistence, or synchronization for concurrent access.

## License

Released under the [MIT License](LICENSE). Part of [square-one](https://github.com/omanshchoudhary/square-one), a collection of systems and CS projects.
