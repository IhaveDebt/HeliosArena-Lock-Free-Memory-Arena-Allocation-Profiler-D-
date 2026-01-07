import core.atomic;
import core.thread;
import core.time;
import std.stdio;
import std.datetime;
import std.array;
import std.algorithm;

struct AllocationRecord {
    size_t size;
    SysTime timestamp;
}

class LockFreeArena {
private:
    ubyte[] buffer;
    shared size_t offset;
    shared AllocationRecord[] records;

public:
    this(size_t capacity) {
        buffer = new ubyte[capacity];
        offset = 0;
        records = [];
    }

    void* allocate(size_t size) {
        size_t oldOffset;
        size_t newOffset;

        do {
            oldOffset = atomicLoad(offset);
            newOffset = oldOffset + size;

            if (newOffset > buffer.length) {
                writeln("Memory limit exceeded");
                return null;
            }
        } while (!atomicCas(offset, oldOffset, newOffset));

        recordAllocation(size);
        return cast(void*) &buffer[oldOffset];
    }

    void recordAllocation(size_t size) {
        synchronized {
            records ~= AllocationRecord(size, SysTime.now());
        }
    }

    void report() {
        writeln("\n=== HeliosArena Allocation Report ===");
        writeln("Total Allocations: ", records.length);

        size_t total;
        foreach (r; records) {
            total += r.size;
        }

        writeln("Total Bytes Allocated: ", total);
        writeln("Average Allocation Size: ",
            records.length > 0 ? total / records.length : 0);

        auto grouped =
            records
            .map!(r => r.size)
            .array
            .sort;

        writeln("Largest Allocation: ",
            grouped.length > 0 ? grouped[$ - 1] : 0);
    }
}

void worker(LockFreeArena arena, int id) {
    foreach (i; 0 .. 100) {
        auto size = cast(size_t)((i + id) * 16);
        arena.allocate(size);
        Thread.sleep(1.msecs);
    }
}

void main() {
    auto arena = new LockFreeArena(1024 * 1024);

    Thread[] workers;
    foreach (i; 0 .. 4) {
        workers ~= new Thread({
            worker(arena, i);
        });
    }

    foreach (t; workers) t.start();
    foreach (t; workers) t.join();

    arena.report();
}
