## Q1. Signal update and local variables

### Output

```text
5 0
2
9
```

All outputs occur at 0 ns, but in different delta cycles.

### Execution Trace

| Operation | x | Current Signal Value | Pending Signal Value |
|---|---:|---:|---:|
| Initialization | 2 | 0 | 0 |
| s.write(x) | 2 | 0 | 2 |
| x = 5 | 5 | 0 | 2 |
| First print | 5 | 0 | 2 |
| First update | 5 | 2 | 2 |
| s.write(s.read()+3) | 5 | 2 | 5 |
| s.write(s.read()+7) | 5 | 2 | 9 |
| Second print | 5 | 2 | 9 |
| Second update | 5 | 9 | 9 |
| Third print | 5 | 9 | 9 |

Committed signal values:

```text
0 -> 2 -> 9
```

### Explanation

- Ordinary C++ variables are updated immediately.
- sc_signal.write() schedules an update instead of immediately changing the current value.
- Both subsequent write operations read the current value, which is 2.
- The first write schedules 5, and the second write replaces it with 9.
- Multiple writes by the same writer in one evaluation phase result in the last written value being committed.
- wait(SC_ZERO_TIME) allows the update phase to occur without advancing simulation time.

---

## Q2. Event timing and missed notifications

### Output

```text
A 4 ns
```

B is never printed.

### Execution Trace

| Time | Sender | Receiver |
|---|---|---|
| 0 ns | Schedules e at 8 ns | wait(1,SC_NS) |
| 0 ns | Replaces notification with 4 ns | Waiting |
| 0 ns | Notification at 6 ns is ignored | Waiting |
| 1 ns | Waiting until 5 ns | wait(e) |
| 4 ns | Scheduled event occurs | Prints A |
| 4 ns | Waiting | wait(2,SC_NS) |
| 5 ns | Immediate notification | Receiver misses event |
| 6 ns | Terminated | Executes wait(e) again |

### Explanation

A single sc_event can have only one pending notification.

For timed notifications, the earliest pending notification takes priority.

```cpp
e.notify(8,SC_NS);
e.notify(4,SC_NS);
e.notify(6,SC_NS);
```

The final scheduled notification occurs at 4 ns.

At 5 ns, the receiver is waiting for its 2 ns timeout rather than event e. Therefore, it misses the immediate notification.

At 6 ns, it begins waiting for e again, but no future notification exists.

### Final State

The receiver remains suspended at its second wait(e).

The sender has terminated. If no other simulation activity exists, the simulation has no further events to process.

---

## Q3.



















把答案寫在每個題目後面方便對照查找












以下是完整的 Markdown 原始文字，保留 Q1–Q17 的題目與程式碼，並將 Answer、Execution Trace、Explanation 直接放在每一題後面，方便你直接貼回原本的 .md 檔案對照複習。
# Practice Exam with Answers

## Q1. Signal update and local variables (L2, L6)

```cpp
// s is sc_signal<int>, initially 0; single thread
int x=2;
s.write(x);
x=5;
cout << x << ' ' << s.read() << '\n';
wait(SC_ZERO_TIME);
s.write(s.read()+3);
s.write(s.read()+7);
cout << s.read() << '\n';
wait(SC_ZERO_TIME);
cout << s.read() << '\n';
```

Give all printed values and the committed signal values after each update.

### Answer

```text
5 0
2
9
```

All outputs occur at 0 ns in different delta cycles.

### Execution Trace

| Operation | x | Current Signal | Pending Signal |
|---|---:|---:|---:|
| Initialization | 2 | 0 | 0 |
| s.write(x) | 2 | 0 | 2 |
| x = 5 | 5 | 0 | 2 |
| First print | 5 | 0 | 2 |
| First update | 5 | 2 | 2 |
| s.write(s.read()+3) | 5 | 2 | 5 |
| s.write(s.read()+7) | 5 | 2 | 9 |
| Second print | 5 | 2 | 9 |
| Second update | 5 | 9 | 9 |
| Third print | 5 | 9 | 9 |

Committed signal values:

```text
0 -> 2 -> 9
```

### Explanation

Ordinary C++ variables are updated immediately, while
sc_signal.write() schedules an update.

Both subsequent write operations read the current signal
value of 2.

The first write schedules 5, and the second write replaces
the pending value with 9.

For multiple writes by the same writer within one evaluation
phase, the last written value is committed.

wait(SC_ZERO_TIME) allows the update phase to occur without
advancing simulation time.

---

## Q2. Event timing and missed notifications (L3)

```cpp
sc_event e;

void sender() {
    e.notify(8,SC_NS);
    e.notify(4,SC_NS);
    e.notify(6,SC_NS);
    wait(5,SC_NS);
    e.notify();
}

void receiver() {
    wait(1,SC_NS);
    wait(e);
    cout << "A " << sc_time_stamp() << '\n';

    wait(2,SC_NS);
    wait(e);
    cout << "B " << sc_time_stamp() << '\n';
}
```

What is printed? What is the receiver's final state?

### Answer

```text
A 4 ns
```

B is never printed.

### Execution Trace

| Time | Sender | Receiver |
|---|---|---|
| 0 ns | Schedules e at 8 ns | wait(1 ns) |
| 0 ns | Replaces notification with 4 ns | Waiting |
| 0 ns | Notification at 6 ns is ignored | Waiting |
| 1 ns | Waiting until 5 ns | wait(e) |
| 4 ns | Scheduled notification occurs | Prints A |
| 4 ns | Waiting | wait(2 ns) |
| 5 ns | Immediate notification | Misses event |
| 6 ns | Terminated | Executes wait(e) again |

### Explanation

A single sc_event can have only one pending delayed notification.

For timed notifications, the earliest pending notification
takes priority.

Therefore:

```cpp
e.notify(8,SC_NS);
e.notify(4,SC_NS);
e.notify(6,SC_NS);
```

results in one notification at 4 ns.

At 5 ns, the receiver is waiting for its 2 ns timeout rather
than event e.

The immediate notification is therefore missed.

At 6 ns, the receiver starts waiting for e again, but no
future notification exists.

### Final State

The receiver remains suspended at its second wait(e).

The sender has terminated.

If there are no other pending events, the simulation has no
further activity to process.

---

## Q3. Delta notification and scheduling (L3)

```cpp
sc_event e;

void A() {
    e.notify(SC_ZERO_TIME);
    cout << "A\n";
}

void B() {
    wait(e);
    cout << "B\n";
}

void C() {
    wait(2,SC_NS);
    cout << "C\n";
}
```

Give the output and times.

Explain why notification order is independent of the initial
thread order in this example.

What changes if the notification is immediate?

### Answer

```text
A    // 0 ns
B    // 0 ns, later delta cycle
C    // 2 ns
```

### Execution Trace

| Time | Phase | Action |
|---|---|---|
| 0 ns | Evaluation | A schedules delta notification |
| 0 ns | Evaluation | A prints A and terminates |
| 0 ns | Evaluation | B executes wait(e) |
| 0 ns | Evaluation | C executes wait(2 ns) |
| 0 ns | Delta notification | Event e is delivered |
| 0 ns | Next evaluation | B prints B |
| 2 ns | Evaluation | C prints C |

The exact initial execution order of A, B, and C is
unspecified, but the output above is unchanged.

### Explanation

notify(SC_ZERO_TIME) schedules an event for the delta
notification phase.

All initially runnable processes have an opportunity to
execute before the delta notification is delivered.

Therefore, B reaches wait(e) before e is delivered.

### Immediate Notification Case

Replace:

```cpp
e.notify(SC_ZERO_TIME);
```

with:

```cpp
e.notify();
```

Case 1: A executes before B reaches wait(e).

```text
A    // 0 ns
C    // 2 ns
```

B misses the event and remains suspended.

Case 2: B reaches wait(e) before A executes.

```text
A    // 0 ns
B    // 0 ns
C    // 2 ns
```

B successfully receives the event.

Immediate notification introduces a scheduling-dependent
race condition in this example.

---

## Q4. Method invocation and dynamic sensitivity (L4)

```cpp
int total=0;

void m() {
    // SC_METHOD, sensitive << e;
    // no dont_initialize()

    int x=0;
    cout << ++x << ':' << ++total << '\n';

    if(total==1)
        next_trigger(4,SC_NS);
}

void stim() {
    wait(1,SC_NS);
    e.notify();

    wait(5,SC_NS);
    e.notify();
}
```

Give each output and its time.

What happens to the 1 ns notification?

### Answer

```text
1:1    // 0 ns
1:2    // 4 ns
1:3    // 6 ns
```

### Execution Trace

| Time | Event | x | total | Output |
|---|---|---:|---:|---|
| 0 ns | Initialization | 1 | 1 | 1:1 |
| 1 ns | e.notify() | - | 1 | None |
| 4 ns | Dynamic timeout | 1 | 2 | 1:2 |
| 6 ns | e.notify() | 1 | 3 | 1:3 |

### Explanation

At 0 ns, m() executes automatically because
dont_initialize() is not specified.

The first invocation executes:

```cpp
next_trigger(4,SC_NS);
```

This temporarily replaces the static sensitivity to e
with a dynamic timeout.

The notification at 1 ns is ignored.

At 4 ns, the timeout triggers m() again.

Because no new next_trigger() is called during this
invocation, static sensitivity is restored.

At 6 ns, e triggers m() again.

The local variable x is initialized to zero on every
method invocation.

The member variable total retains its value between
invocations.

---

## Q5. Traffic-light protocol repair (L4)

Using the lecture's traffic-light code, trace the input
sequence F,R,R.

Identify printed times and both threads' final wait conditions.

Rewrite the RED branch so a redundant R does not deadlock.

Either ignore redundant R or explicitly complete an off/on cycle.

### Relevant Code

```cpp
void sig_ctrl() {
    enum directions {RED='R', OFF='F'};
    char dir;

    bool did_red = false;

    wait(SC_ZERO_TIME);

    while(true) {
        cin >> dir;

        switch(dir) {
            case RED:
                sigs_off.notify();
                red_on.notify();
                wait(red_is_on);
                did_red = true;
                break;

            case OFF:
                sigs_off.notify();

                if(did_red)
                    wait(red_is_off);

                did_red = false;
                break;
        }
    }
}
```

```cpp
void red_sig() {
    while(true) {
        wait(red_on);
        wait(3,SC_MS);

        cout << "Red light is turned on!" << endl;
        red_is_on.notify();

        wait(sigs_off);
        wait(10,SC_MS);

        cout << "Red light is turned off." << endl;
        red_is_off.notify();
    }
}
```

### Answer

```text
Red light is turned on!     // 3 ms
Red light is turned off.    // 13 ms
```

The system then deadlocks.

### Execution Trace

| Time | Input / Action | Result |
|---|---|---|
| 0 ms | Input F | sigs_off is notified |
| 0 ms | did_red is false | Controller does not wait |
| 0 ms | First R | red_on wakes red_sig |
| 0 ms | Controller | wait(red_is_on) |
| 0 ms | Red-light process | wait(3 ms) |
| 3 ms | Red light turns on | Prints ON message |
| 3 ms | red_is_on.notify() | Controller resumes |
| 3 ms | did_red = true | Controller accepts next input |
| 3 ms | Second R | sigs_off wakes red_sig |
| 3 ms | red_on.notify() | Notification is missed |
| 3 ms | Controller | wait(red_is_on) |
| 3 ms | Red-light process | wait(10 ms) |
| 13 ms | Red light turns off | Prints OFF message |
| 13 ms | red_is_off.notify() | Controller is not waiting for it |
| 13 ms | Red-light process | wait(red_on) |

### Final State

| Process | Final Wait Condition |
|---|---|
| sig_ctrl | wait(red_is_on) |
| red_sig | wait(red_on) |

Neither process can continue.

### Repair 1: Ignore Redundant R

```cpp
case RED:
    if(did_red)
        break;

    sigs_off.notify();
    red_on.notify();

    wait(red_is_on);
    did_red = true;
    break;
```

If the red light is already on, the controller ignores
the redundant request.

### Repair 2: Complete the Off/On Cycle

```cpp
case RED:
    if(did_red) {
        sigs_off.notify();
        wait(red_is_off);
        did_red = false;
    }

    red_on.notify();
    wait(red_is_on);

    did_red = true;
    break;
```

With the second repair, the output for F,R,R becomes:

```text
Red light is turned on!     // 3 ms
Red light is turned off.    // 13 ms
Red light is turned on!     // 16 ms
```

### Explanation

sc_event does not remember previous notifications.

The original RED branch sends red_on before the red-light
process has finished turning off.

The second repair waits for the off acknowledgement before
sending another on request.

The timing assumes the input sequence is available when
requested. Real-world keyboard input does not directly
advance simulation time.

---

## Q6. Event queue (L4)

At 0 ns, a producer executes the following without yielding.

An initialized observer prints each occurrence of
q.default_event() and immediately waits again.

```cpp
sc_event_queue q;

q.notify(6,SC_NS);
q.notify(2,SC_NS);

q.cancel_all();

q.notify(3,SC_NS);
q.notify(1,SC_NS);
q.notify(1,SC_NS);
q.notify(SC_ZERO_TIME);
```

List observer timestamps in order.

Repeat the question replacing the queue with one sc_event
and replacing cancel_all() with cancel() and the observer's
event with that event.

### Answer: sc_event_queue

```text
0 ns
1 ns
1 ns
3 ns
```

The two notifications at 1 ns occur in separate delta cycles.

### Execution Trace

| Operation | Pending Notifications |
|---|---|
| notify(6 ns) | 6 |
| notify(2 ns) | 2, 6 |
| cancel_all() | Empty |
| notify(3 ns) | 3 |
| notify(1 ns) | 1, 3 |
| notify(1 ns) | 1, 1, 3 |
| notify(SC_ZERO_TIME) | 0, 1, 1, 3 |

### Explanation

sc_event_queue preserves multiple pending notifications.

It also preserves multiple notifications scheduled for
the same simulation time.

Separate delta cycles allow the observer to receive
both notifications at 1 ns.

### Answer: sc_event

```text
0 ns
```

### Execution Trace

| Operation | Pending Notification |
|---|---|
| notify(6 ns) | 6 ns |
| notify(2 ns) | 2 ns |
| cancel() | None |
| notify(3 ns) | 3 ns |
| notify(1 ns) | 1 ns |
| notify(1 ns) | 1 ns |
| notify(SC_ZERO_TIME) | Delta notification at 0 ns |

### Explanation

Unlike sc_event_queue, sc_event maintains only one pending
delayed notification.

The delta notification replaces the pending timed
notification.

Therefore, there are no notifications at 1 ns or 3 ns.

---

## Q7. FIFO and delta cycles (L6)

```cpp
// Initially empty FIFO depth 2, single thread
int x=-1;

f.write(4);
f.write(9);

bool ok=f.nb_read(x);

cout << ok << ' ' << x << '\n';

wait(SC_ZERO_TIME);

int a=f.read();
int b=f.read();

cout << a << ' ' << b << '\n';
cout << f.num_free() << '\n';

wait(SC_ZERO_TIME);

cout << f.num_free() << '\n';
```

Give all output values.

Explain the difference between consuming an entry and the
visibility of a freed slot.

### Answer

```text
0 -1
4 9
0
2
```

All outputs occur at 0 ns.

### Execution Trace

| Operation | num_available() | num_free() |
|---|---:|---:|
| Initialization | 0 | 2 |
| write(4) | 0 | 1 |
| write(9) | 0 | 0 |
| Failed nb_read(x) | 0 | 0 |
| First update | 2 | 0 |
| read() returns 4 | 1 | 0 |
| read() returns 9 | 0 | 0 |
| Second update | 0 | 2 |

### Explanation

The two writes immediately consume the available
write capacity.

However, the newly written entries become readable only
after the FIFO update phase.

Therefore, the first nb_read() fails and leaves x unchanged.

After the first wait(SC_ZERO_TIME), both entries are readable.

Reading the entries immediately reduces num_available().

However, the newly freed write capacity does not become
visible until the next update phase.

Consequently, num_free() is still zero immediately after
both reads.

After the second wait(SC_ZERO_TIME), num_free() becomes 2.

### Key Rule

Writes immediately consume writable capacity.

Reads immediately consume readable entries.

Newly written data and newly freed slots become available
to the opposite operation after the channel update.

---

## Q8. Mutex with three requesters (L6)

A acquires a mutex at 0 ns and holds it until 6 ns.

B requests it at 2 ns with a blocking lock and holds it
for 4 ns after acquisition.

C tries trylock() at 3 ns, prints the return code, and
exits if unsuccessful.

Give all acquisition/release timestamps and C's output.

Explain whether C's failure adds simulated time.

### Answer

| Process | Request Time | Acquisition Time | Release Time |
|---|---:|---:|---:|
| A | 0 ns | 0 ns | 6 ns |
| B | 2 ns | 6 ns | 10 ns |
| C | 3 ns | Failed | None |

C prints:

```text
-1    // 3 ns
```

### Execution Trace

| Time | Action | Mutex Owner |
|---|---|---|
| 0 ns | A acquires mutex | A |
| 2 ns | B calls lock() and blocks | A |
| 3 ns | C calls trylock() and fails | A |
| 6 ns | A releases mutex | None |
| 6 ns | B acquires mutex | B |
| 10 ns | B releases mutex | None |

### Explanation

lock() blocks the calling process when the mutex is
owned by another process.

trylock() returns immediately.

Its return values are:

```text
0  : success
-1 : failure
```

C's failed trylock() does not itself consume any
simulation time.

B holds the mutex for 4 ns after acquiring it:

```text
6 ns + 4 ns = 10 ns
```

A process does not automatically release its mutex
when executing wait().

---

## Q9. Semaphore synchronization (L6)

```cpp
sc_semaphore s(0);

void A() {
    s.post();
    s.post();

    wait(5,SC_NS);

    s.post();
}

void B() {
    wait(1,SC_NS);

    for(int i=0;i<3;i++) {
        s.wait();
        cout << i << " @ " << sc_time_stamp() << '\n';
    }
}
```

Give printed timestamps and final semaphore value.

Explain why the first two notifications are not lost even
though B is not waiting at 0 ns.

### Answer

```text
0 @ 1 ns
1 @ 1 ns
2 @ 5 ns
```

Final semaphore value:

```text
0
```

### Execution Trace

| Time | Operation | Counter |
|---|---|---:|
| 0 ns | Initialization | 0 |
| 0 ns | A: post() | 1 |
| 0 ns | A: post() | 2 |
| 1 ns | B: first wait() | 1 |
| 1 ns | B: prints 0 | 1 |
| 1 ns | B: second wait() | 0 |
| 1 ns | B: prints 1 | 0 |
| 1 ns | B: third wait() blocks | 0 |
| 5 ns | A: post() | 1 |
| 5 ns | B: acquires token | 0 |
| 5 ns | B: prints 2 | 0 |

### Explanation

A semaphore stores available tokens in a counter.

Unlike sc_event, a semaphore does not require a process
to be waiting when post() is called.

The first two post() operations accumulate two tokens.

B consumes both tokens immediately at 1 ns.

Its third wait() blocks until A posts another token at 5 ns.

---

## Q10. Port binding and export (L7)

```cpp
// Producer has sc_port<sc_fifo_out_if<int>> p;
// Filter has sc_port<sc_fifo_in_if<int>> i;
// Filter has sc_port<sc_fifo_out_if<int>> o;
// Sink has sc_port<sc_fifo_in_if<int>> i;

// Parent constructor:
prod.p(f1);
filt.i(f1);
filt.o(f2);
sink.i(f2);
```

Draw the modules, FIFO channels and arrows.

Producer writes 3 then 5 to a depth-2 FIFO.

Filter reads twice, multiplying each value by 2 and writing
to another depth-2 FIFO.

Sink reads twice and prints.

Assume no explicit timing delays.

Predict the output and times.

How could f2 be made an internal channel in Filter,
exposed only for external reads?

### Answer: Architecture

```text
+----------+     +------+     +--------+     +------+     +------+
| Producer |     |  f1  |     | Filter |     |  f2  |     | Sink |
|        p |---->| FIFO |---->| i    o |---->| FIFO |---->| i    |
+----------+     +------+     +--------+     +------+     +------+
                  Depth 2                     Depth 2
```

Data flow:

```text
Producer -> f1 -> Filter -> f2 -> Sink
```

Producer writes:

```text
3, 5
```

Filter multiplies each entry by 2:

```text
6, 10
```

### Output

```text
6     // 0 ns
10    // 0 ns
```

### Execution Trace

| Time | Phase | Operation |
|---|---|---|
| 0 ns | Evaluation | Producer writes 3 and 5 |
| 0 ns | Update | f1 entries become readable |
| 0 ns | Later evaluation | Filter reads 3 and 5 |
| 0 ns | Later evaluation | Filter writes 6 and 10 |
| 0 ns | Update | f2 entries become readable |
| 0 ns | Later evaluation | Sink reads and prints 6 and 10 |

No explicit nonzero timing delay exists.

Therefore, the entire data transfer completes at the
same simulation time through multiple delta cycles.

### Making f2 an Internal Channel

```cpp
SC_MODULE(Filter) {
    sc_port<sc_fifo_in_if<int>> i;

    sc_fifo<int> f2;

    sc_export<sc_fifo_in_if<int>> exp;

    void run() {
        for(int n=0; n<2; n++) {
            int x = i->read();
            f2.write(x*2);
        }
    }

    SC_CTOR(Filter) : f2("f2",2) {
        exp(f2);
        SC_THREAD(run);
    }
};
```

Parent constructor:

```cpp
prod.p(f1);
filt.i(f1);
sink.i(filt.exp);
```

New architecture:

```text
                       +-------------------------+
                       | Filter                  |
+----------+   +----+  |     +---------+         |   +------+
| Producer |-->| f1 |->| i ->| Process |         |   | Sink |
+----------+   +----+  |     +----+----+         |   |      |
                       |          |              |   |      |
                       |          v              |   |      |
                       |       FIFO f2 -> exp ---|-->| i    |
                       +-------------------------+   +------+
```

### Explanation

sc_port is used to access an interface.

sc_export exposes an interface implemented inside a module.

The export provides sc_fifo_in_if<int>, so external
modules can read from f2 but cannot write through this
interface.

Port binding and export do not themselves add latency.

---

## Q11. Arbitration trace (L8)

Use round-robin with pointer initially 2, four masters
numbered 0-3, and one grant per slot.

Advance pointer only after a successful grant.

Requests across five slots are:

```text
{0,2,3}
{0,3}
{0,1}
{}
{1,2}
```

Give each grant and pointer after each slot.

For the same requests, give fixed priority grants with
master 0 highest.

### Answer: Round-Robin Arbitration

Assume the pointer indicates the first master to examine.

After granting master g:

```text
pointer = (g + 1) mod 4
```

| Slot | Requests | Initial Pointer | Grant | New Pointer |
|---|---|---:|---:|---:|
| 1 | {0,2,3} | 2 | 2 | 3 |
| 2 | {0,3} | 3 | 3 | 0 |
| 3 | {0,1} | 0 | 0 | 1 |
| 4 | {} | 1 | None | 1 |
| 5 | {1,2} | 1 | 1 | 2 |

Grant sequence:

```text
2, 3, 0, None, 1
```

Pointer sequence after each slot:

```text
3, 0, 1, 1, 2
```

### Answer: Fixed Priority Arbitration

Priority order:

```text
0 > 1 > 2 > 3
```

| Slot | Requests | Grant |
|---|---|---:|
| 1 | {0,2,3} | 0 |
| 2 | {0,3} | 0 |
| 3 | {0,1} | 0 |
| 4 | {} | None |
| 5 | {1,2} | 1 |

Grant sequence:

```text
0, 0, 0, None, 1
```

### Explanation

Round-robin searches cyclically from the current pointer.

For example, when the pointer is 2:

```text
Search order: 2 -> 3 -> 0 -> 1
```

The first requesting master receives the grant.

If no request exists, the pointer remains unchanged.

Fixed priority always selects the highest-priority
requesting master, independent of previous grants.

---

## Q12. Bus pipeline and crossbar (L8)

Assume 5 ns cycles, six transfers, one address phase plus
one data phase per transfer, no overhead or stalls.

Calculate total time for pipelined and nonpipelined
transfers, first-transfer latency, and steady-state throughput.

For three masters accessing three distinct slaves
simultaneously, explain how a fully connected crossbar
could change the schedule compared with a single shared bus.

### Answer: Nonpipelined Bus

Each transfer requires two cycles:

```text
Address phase: 5 ns
Data phase:    5 ns
```

Timing diagram:

```text
Cycle:   1  2  3  4  5  6  7  8  9 10 11 12

T1:      A  D
T2:            A  D
T3:                  A  D
T4:                        A  D
T5:                              A  D
T6:                                    A  D
```

Total cycles:

```text
6 * 2 = 12 cycles
```

Total time:

```text
12 * 5 ns = 60 ns
```

First-transfer latency:

```text
2 cycles = 10 ns
```

Steady-state throughput:

```text
1 transfer / 2 cycles
= 1 transfer / 10 ns
= 100 million transfers/second
```

### Answer: Pipelined Bus

The address phase of the next transfer overlaps with the
data phase of the previous transfer.

```text
Cycle:   1  2  3  4  5  6  7

T1:      A  D
T2:         A  D
T3:            A  D
T4:               A  D
T5:                  A  D
T6:                     A  D
```

Total cycles:

```text
6 + 1 = 7 cycles
```

Total time:

```text
7 * 5 ns = 35 ns
```

First-transfer latency:

```text
2 cycles = 10 ns
```

Steady-state throughput:

```text
1 transfer / cycle
= 1 transfer / 5 ns
= 200 million transfers/second
```

### Comparison

| Metric | Nonpipelined | Pipelined |
|---|---:|---:|
| Total cycles | 12 | 7 |
| Total time | 60 ns | 35 ns |
| First-transfer latency | 10 ns | 10 ns |
| Steady-state throughput | 100 M/s | 200 M/s |

### Answer: Crossbar

A single shared nonpipelined bus:

```text
Cycle:       1  2  3  4  5  6

M0 -> S0:    A  D
M1 -> S1:          A  D
M2 -> S2:                A  D
```

Total time:

```text
6 cycles = 30 ns
```

A single shared pipelined bus:

```text
Cycle:       1  2  3  4

M0 -> S0:    A  D
M1 -> S1:       A  D
M2 -> S2:          A  D
```

Total time:

```text
4 cycles = 20 ns
```

A fully connected crossbar with independent paths:

```text
Cycle:       1  2

M0 -> S0:    A  D
M1 -> S1:    A  D
M2 -> S2:    A  D
```

Total time under the same idealized phase assumptions:

```text
2 cycles = 10 ns
```

### Explanation

A shared bus limits the number of simultaneous transfers.

A crossbar can allow multiple independent master-slave
connections at the same time.

If multiple masters request the same slave, arbitration
may still be necessary.

Pipelining improves throughput without necessarily
reducing individual transfer latency.

---

## Q13. Dynamic processes and reference binding (L9)

```cpp
void worker(int n, int& x) {
    wait(n,SC_NS);

    x+=n;

    cout << x << " @ " << sc_time_stamp() << '\n';
}

void parent() {
    int x=10;

    SC_FORK
        sc_spawn(sc_bind(&worker,2,sc_ref(x))),
        sc_spawn(sc_bind(&worker,5,sc_ref(x)))
    SC_JOIN

    cout << "final " << x << '\n';
}
```

Give the output and times.

What would the parent's final x be if each worker instead
took its second parameter by value and used a copied x
(no sc_ref)?

### Answer: Pass by Reference

```text
12 @ 2 ns
17 @ 5 ns
final 17       // 5 ns
```

### Execution Trace

| Time | Action | Shared x |
|---|---|---:|
| 0 ns | Parent initializes x | 10 |
| 0 ns | Spawn worker(2,x) | 10 |
| 0 ns | Spawn worker(5,x) | 10 |
| 0 ns | Parent blocks at SC_JOIN | 10 |
| 2 ns | First worker executes x += 2 | 12 |
| 2 ns | First worker terminates | 12 |
| 5 ns | Second worker executes x += 5 | 17 |
| 5 ns | Second worker terminates | 17 |
| 5 ns | SC_JOIN completes | 17 |

### Explanation

sc_ref(x) causes both workers to access the same
parent variable.

The two workers execute concurrently.

SC_JOIN waits until both workers have terminated.

Total elapsed time:

```text
max(2,5) = 5 ns
```

It is not 7 ns because the two waits overlap.

### Answer: Pass by Value

Modify the worker:

```cpp
void worker(int n, int x) {
    wait(n,SC_NS);

    x+=n;

    cout << x << " @ " << sc_time_stamp() << '\n';
}
```

Modify the binding:

```cpp
SC_FORK
    sc_spawn(sc_bind(&worker,2,x)),
    sc_spawn(sc_bind(&worker,5,x))
SC_JOIN
```

Output:

```text
12 @ 2 ns
15 @ 5 ns
final 10       // 5 ns
```

Each worker receives its own copy of x.

The original parent variable remains 10.

---

## Q14. Dynamic-process termination (L9)

```cpp
void child() {
    cout << "child\n";
}

void parent() {
    auto h=sc_spawn(sc_bind(&child));

    wait(1,SC_NS);

    wait(h.terminated_event());

    cout << "parent\n";
}
```

Trace the output and explain why the parent cannot continue.

Repair the code using the process handle.

### Answer

```text
child    // 0 ns
```

The parent is never printed.

### Execution Trace

| Time | Parent | Child |
|---|---|---|
| 0 ns | Spawns child | Runnable |
| 0 ns | wait(1 ns) | Prints child |
| 0 ns | Waiting | Terminates |
| 0 ns | Waiting | Termination event occurs |
| 1 ns | wait(h.terminated_event()) | Already terminated |

### Explanation

The child terminates at 0 ns.

The parent begins waiting for its termination event
at 1 ns.

Because sc_event does not remember past notifications,
the parent misses the termination event.

No additional termination notification will occur.

### Repair

```cpp
void parent() {
    auto h=sc_spawn(sc_bind(&child));

    wait(1,SC_NS);

    if(!h.terminated())
        wait(h.terminated_event());

    cout << "parent\n";
}
```

Corrected output:

```text
child     // 0 ns
parent    // 1 ns
```

### Key Rule

terminated() reports the current process state.

terminated_event() reports the event of termination.

Always check the termination state before waiting when
the target process might already have terminated.

---

## Q15. Clock and SC_CTHREAD (L10)

A clock has period 12 ns, duty cycle 25%, first rising
edge at 3 ns.

Draw the first three cycles.

A clocked thread begins at the first positive edge and
prints A, executes wait(2), prints B, executes wait(),
and prints C.

Assume no reset.

Give the three print times.

A separate method sensitive to positive edges has
dont_initialize() and toggles a signal initialized to false.

Give its first four committed values.

### Answer: Clock Parameters

```text
Period    = 12 ns
Duty cycle = 25%

High time = 12 * 0.25 = 3 ns
Low time  = 12 * 0.75 = 9 ns
```

Clock declaration:

```cpp
sc_clock clk("clk",12,SC_NS,0.25,3,SC_NS,true);
```

### Clock Edges

```text
Positive edges: 3, 15, 27, 39, 51, ... ns
Negative edges: 6, 18, 30, 42, 54, ... ns
```

### Waveform

```text
         +---+         +---+         +---+
         |   |         |   |         |   |
---------+   +---------+   +---------+   +---------
         3   6         15  18        27  30        39
```

| Interval | Clock Value |
|---|---:|
| 0-3 ns | 0 |
| 3-6 ns | 1 |
| 6-15 ns | 0 |
| 15-18 ns | 1 |
| 18-27 ns | 0 |
| 27-30 ns | 1 |
| 30-39 ns | 0 |

### Answer: SC_CTHREAD

Equivalent process:

```cpp
void run() {
    cout << "A\n";

    wait(2);

    cout << "B\n";

    wait();

    cout << "C\n";
}
```

Registration:

```cpp
SC_CTHREAD(run,clk.pos());
```

Output:

```text
A    // 3 ns
B    // 27 ns
C    // 39 ns
```

### Execution Trace

| Time | Action |
|---|---|
| 3 ns | Prints A, executes wait(2) |
| 15 ns | First subsequent positive edge |
| 27 ns | Second subsequent positive edge, prints B |
| 39 ns | Next positive edge, prints C |

### Answer: Toggle Method

```cpp
void toggle() {
    s.write(!s.read());
}
```

Registration:

```cpp
SC_METHOD(toggle);
sensitive << clk.pos();
dont_initialize();
```

| Time | Old Value | Scheduled Value | Committed Value |
|---|---:|---:|---:|
| 3 ns | 0 | 1 | 1 |
| 15 ns | 1 | 0 | 0 |
| 27 ns | 0 | 1 | 1 |
| 39 ns | 1 | 0 | 0 |

First four committed values after toggle operations:

```text
1, 0, 1, 0
```

### Explanation

SC_CTHREAD begins execution on the specified clock edge.

wait(n) counts subsequent clock edges, not nanoseconds.

dont_initialize() prevents the method from running during
initialization, but does not prevent clock-triggered execution.

The signal changes only after the update phase.

---

## Q16. Integer and fixed-point trace (L2, L10)

```cpp
sc_uint<3> u=6;
u=u+3;

sc_int<4> s=-8;
s=s-1;

sc_fixed<6,3,SC_TRN,SC_SAT> f=4.2;
sc_fixed<6,3,SC_TRN,SC_WRAP> g=4.2;
```

Calculate u, s, f, g.

State the fixed-point step size and signed representable range.

Show the overflow reasoning.

### Answer

```text
u = 1
s = 7
f = 3.875
g = -3.875
```

### Part 1: Unsigned Integer

```cpp
sc_uint<3> u=6;
u=u+3;
```

Representable range:

```text
0 to 2^3 - 1
= 0 to 7
```

Calculation:

```text
6 + 3 = 9

9 mod 8 = 1
```

Binary representation:

```text
6 = 110
3 = 011

  110
+ 011
-----
 1001

Keep the lowest 3 bits:

001 = 1
```

Therefore:

```text
u = 1
```

### Part 2: Signed Integer

```cpp
sc_int<4> s=-8;
s=s-1;
```

Signed representable range:

```text
-2^3 to 2^3 - 1
= -8 to 7
```

Calculation:

```text
-8 - 1 = -9
```

With 4-bit two's complement wraparound:

```text
-9 + 16 = 7
```

Binary:

```text
-8 = 1000

1000 - 0001 = 0111

0111 = 7
```

Therefore:

```text
s = 7
```

### Part 3: Fixed-Point Format

```cpp
sc_fixed<6,3,SC_TRN,SC_SAT>
```

Parameters:

```text
Total word length = 6 bits
Integer word length = 3 bits, including the sign bit
Fractional bits = 6 - 3 = 3 bits
```

Step size:

```text
LSB = 2^(-3) = 0.125
```

Signed representable range:

```text
Minimum = -2^(3-1)
        = -4

Maximum = 2^(3-1) - 2^(-3)
        = 4 - 0.125
        = 3.875
```

Therefore:

```text
Range = [-4, 3.875]
```

### Part 4: Quantization

The original value is:

```text
4.2
```

SC_TRN truncates the value toward negative infinity.

For this positive value:

```text
floor(4.2 / 0.125) = 33

33 * 0.125 = 4.125
```

Quantized value:

```text
4.125
```

This exceeds the maximum representable value of 3.875.

### Part 5: Saturation

```cpp
sc_fixed<6,3,SC_TRN,SC_SAT> f=4.2;
```

SC_SAT clamps the overflowing result to the nearest
representable boundary.

```text
4.125 > 3.875
```

Therefore:

```text
f = 3.875
```

Binary:

```text
011.111
```

### Part 6: Wraparound

```cpp
sc_fixed<6,3,SC_TRN,SC_WRAP> g=4.2;
```

The complete representable interval has width:

```text
2^6 * 0.125 = 8
```

Therefore:

```text
4.125 - 8 = -3.875
```

Binary calculation:

```text
4.125 / 0.125 = 33

33 = 100001 (6 bits)
```

Interpreting 100001 as signed two's complement:

```text
33 - 64 = -31

-31 * 0.125 = -3.875
```

Therefore:

```text
g = -3.875
```

### Final Summary

| Variable | Raw Result | Overflow Behavior | Final Value |
|---|---:|---|---:|
| u | 9 | Unsigned wrap | 1 |
| s | -9 | Signed wrap | 7 |
| f | 4.125 | Saturation | 3.875 |
| g | 4.125 | Signed wrap | -3.875 |

---

## Q17. Integrated scheduling (L3, L4, L6)

```cpp
sc_signal<int> s; // initially 0
sc_event e;

void A() {
    s.write(1);
    e.notify(SC_ZERO_TIME);

    wait(3,SC_NS);

    s.write(2);
    e.notify();
}

void B() {
    wait(e);

    cout << "B1=" << s.read() << '\n';

    wait(e);

    cout << "B2=" << s.read() << '\n';

    wait(SC_ZERO_TIME);

    cout << "B3=" << s.read() << '\n';
}
```

Predict B's three outputs and their timestamps.

Why are the first and second event deliveries different?

### Answer

```text
B1=1    // 0 ns
B2=1    // 3 ns
B3=2    // 3 ns, later delta cycle
```

### Execution Trace

#### Time = 0 ns, Initial Evaluation

A executes:

```cpp
s.write(1);
e.notify(SC_ZERO_TIME);
wait(3,SC_NS);
```

Current signal value:

```text
s.read() = 0
```

Pending signal value:

```text
1
```

B executes:

```cpp
wait(e);
```

Both processes are suspended.

#### Time = 0 ns, Update Phase

The signal update is committed:

```text
s = 1
```

The delta notification is delivered after the update phase.

B becomes runnable.

#### Time = 0 ns, Next Evaluation

B executes:

```cpp
cout << "B1=" << s.read() << '\n';
```

Output:

```text
B1=1
```

B then waits for e again.

#### Time = 3 ns, Evaluation

A resumes:

```cpp
s.write(2);
e.notify();
```

Current signal value:

```text
1
```

Pending signal value:

```text
2
```

Immediate notification makes B runnable during the
current evaluation phase.

A terminates.

B resumes and executes:

```cpp
cout << "B2=" << s.read() << '\n';
```

The signal update has not occurred yet.

Output:

```text
B2=1
```

B then executes:

```cpp
wait(SC_ZERO_TIME);
```

#### Time = 3 ns, Update Phase

The signal update is committed:

```text
s = 2
```

#### Time = 3 ns, Next Evaluation

B resumes:

```cpp
cout << "B3=" << s.read() << '\n';
```

Output:

```text
B3=2
```

### Complete Trace Table

| Time | Phase | Operation | Current s | Pending s | Output |
|---|---|---|---:|---:|---|
| 0 ns | Evaluate | s.write(1) | 0 | 1 | None |
| 0 ns | Evaluate | e.notify(SC_ZERO_TIME) | 0 | 1 | None |
| 0 ns | Update | Commit signal | 1 | 1 | None |
| 0 ns | Delta notification | Wake B | 1 | 1 | None |
| 0 ns | Next evaluate | B reads s | 1 | 1 | B1=1 |
| 3 ns | Evaluate | s.write(2) | 1 | 2 | None |
| 3 ns | Evaluate | e.notify() | 1 | 2 | None |
| 3 ns | Same evaluate | B reads s | 1 | 2 | B2=1 |
| 3 ns | Update | Commit signal | 2 | 2 | None |
| 3 ns | Next evaluate | B reads s | 2 | 2 | B3=2 |

### Explanation

Immediate notification:

```cpp
e.notify();
```

Makes waiting processes runnable during the current
evaluation phase.

They can execute before pending signal updates are committed.

Delta notification:

```cpp
e.notify(SC_ZERO_TIME);
```

Delivers the event after the current evaluation and
update phases.

A process awakened by the delta notification therefore
observes the committed signal value.

### Key Rule

```text
Immediate notification:
Evaluate -> Wake receiver -> Update

Delta notification:
Evaluate -> Update -> Notify -> Wake receiver
```

Both notification types can occur without advancing
simulation time.

The difference is their position in the scheduler's
evaluation/update cycle.

---

# Final Exam Tracing Checklist

When tracing SystemC code, always track:

1. Current simulation time.
2. Current delta cycle or scheduling phase.
3. Runnable and suspended processes.
4. Static and dynamic sensitivity.
5. Pending event notifications.
6. Current and pending signal values.
7. FIFO readable entries and writable capacity.
8. Mutex ownership.
9. Semaphore token count.
10. Local and member variable lifetimes.
11. Dynamic process argument binding.
12. Process termination state.

## Common Exam Traps

| Code / Concept | Important Behavior |
|---|---|
| sc_signal.write() | Delayed update |
| Ordinary C++ assignment | Immediate update |
| Multiple signal writes | Last pending value wins |
| notify() | Immediate notification |
| notify(SC_ZERO_TIME) | Delta notification |
| sc_event | One pending delayed notification |
| sc_event_queue | Multiple pending notifications |
| wait(e1 & e2) | Both events must occur during the wait |
| wait(e1 or e2) | First event completes the wait |
| wait(SC_ZERO_TIME) | No simulation-time advancement |
| SC_METHOD | Restarts from function beginning |
| SC_THREAD | Resumes after wait() |
| SC_CTHREAD | Clock-edge-driven thread |
| next_trigger() | Sets next method activation |
| Multiple next_trigger() calls | Last call wins |
| dont_initialize() | Skips initialization invocation |
| FIFO write() | Blocks when full |
| FIFO read() | Blocks when empty |
| FIFO nb_write() | Returns false when full |
| FIFO nb_read() | Returns false when empty |
| FIFO update | Makes new data or freed slots visible |
| Mutex lock() | Blocks when owned by another process |
| Mutex trylock() | Returns -1 on failure |
| Mutex wait() while holding lock | Does not release mutex |
| Semaphore wait() | Consumes a token or blocks |
| Semaphore post() | Adds a token |
| sc_port | Accesses a bound interface |
| sc_export | Exposes an interface |
| sc_spawn() | Creates a new process |
| sc_bind() | Binds function and arguments |
| sc_ref() | Preserves reference binding |
| SC_JOIN | Waits for all spawned processes |
| terminated() | Checks current termination state |
| terminated_event() | Event that may be missed |
| wait(n) in SC_CTHREAD | Waits n clock cycles |
| SC_SAT | Clamps overflow |
| SC_WRAP | Wraps overflow |

## Scheduler Mental Model

```text
Initialization
      |
      v
Evaluation Phase <-------------------+
      |                              |
      v                              |
Update Phase                         |
      |                              |
      v                              |
Delta Notification Phase             |
      |                              |
      +---- More current-time work? -+
      |
      | No
      v
Advance to next scheduled event time
      |
      +---- Return to evaluation
```
