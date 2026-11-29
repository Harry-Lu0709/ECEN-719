# ECEN 468 — SystemC Exam Review

**Lectures 2, 3, 4, 6, 7, 8, 9, and 10 | Code tracing, timing, output prediction, and architecture**

This guide follows the eight supplied lecture decks. The emphasis is on written exam questions: trace a program, predict its output, calculate simulated time, draw a waveform or connection diagram, diagnose a scheduling problem, and complete or repair code. There are no multiple-choice or true/false questions. Worked examples are adapted from the slides or newly constructed to exercise the same concepts. Page references refer to the PDF page numbers. Lecture 5 was not supplied.

## Contents and priorities

| Lecture | Topics | Review priority (study recommendation, not an official exam prediction) |
|---|---|---|
| 2 | Modules, ports, adder, time, VCD, bit vectors | High |
| 3 | Cooperative scheduling, wait, notification, event lists | Very high |
| 4 | Thread vs. method, next_trigger, traffic lights, event queue | Very high |
| 6 | Mutex, semaphore, FIFO, signal updates, resolved logic | Very high |
| 7 | Interfaces, ports, export, binding and diagrams | Very high |
| 8 | Arbitration, bus timing, AMBA, crossbar | High |
| 9 | Dynamic processes, spawn, references, fork/join, hierarchy | Very high |
| 10 | Reports, clock generation, clocked threads, data types | High |

## 0. Universal code-tracing method

Before evaluating any program, write down the initial values, registered processes, their initial activation rules, and each process's current suspension point. For each `sc_signal`, keep **current** and **pending** values separately. For each event, keep the pending notification time and the processes currently waiting on it.

```text
Elaboration (construct objects, register processes, bind ports)
    ↓
Initialization (schedule initial runnable processes)
    ↓
Evaluate runnable processes until none remain
    ↓
Update primitive channels (commit pending signal values)
    ↓
Delta notifications → runnable processes? → evaluate again at SAME time
    ↓ no remaining current-time work
Advance to next scheduled timed event, if any and within run limits
```

- Normal C++ statements consume no simulated time unless they invoke a timing/blocking operation.
- An ordinary SystemC process is cooperative, not preemptively time-sliced. It runs until it yields or returns.
- `notify()` makes waiting processes runnable; it does not immediately call their functions or suspend the caller.
- A `wait()` is a suspension point, not a guarantee that simulated time advances.
- Do not assume that registration order guarantees execution order at a shared timestamp. State a scheduling assumption or list possible outputs when necessary.
- Unless stated otherwise, examples assume no reset or process-control intervention, ordinary single-writer signals, and default initialization of static methods/threads. Delta labels `d0`, `d1`, etc. are relative within the example, not the absolute value of `sc_delta_count()`.
- Code snippets are independent unless stated otherwise. Assume `#include <systemc>`, `#include <iostream>`, `using namespace sc_core; using namespace sc_dt; using namespace std;` and appropriate surrounding module/registration/binding where omitted. Outputs show application messages; simulator banners and diagnostic formatting are omitted. Traces are reasoned manually rather than executed against a SystemC installation.

Use this scratch table on an exam:

| Time / delta | Running process | Action / printed value | Runnable or waiting | Pending update/event |
|---|---|---|---|---|
| 0 / d0 | | | | |

---

## 1. Lecture 2 — SystemC Quick Start

**Slides: pp. 2–14.**

### 1.1 Module, constructor, process, and binding (pp. 2–8)

`SC_MODULE(M)` defines a module derived from `sc_module`. `SC_CTOR(M)` is a constructor shorthand. A constructor creates/configures submodules, binds ports and registers processes; registration does not execute the process body immediately. `sc_main()` constructs the design and starts simulation.

**Worked example 1 — complete adder and testbench**

```cpp
#include <systemc>
#include <iostream>
using namespace sc_core;
using namespace std;

SC_MODULE(Adder) {
    sc_in<int> a, b;
    sc_out<int> c;
    void compute() { c.write(a.read() + b.read()); }
    SC_CTOR(Adder) {
        SC_METHOD(compute);
        sensitive << a << b;
    }
};
SC_MODULE(TB) {
    sc_out<int> a, b;
    sc_in<int> c;
    void run() {
        a.write(2); b.write(3);
        cout << "now " << c.read() << endl;
        wait(SC_ZERO_TIME);
        cout << "d1 " << c.read() << endl;
        wait(SC_ZERO_TIME);
        cout << "d2 " << c.read() << endl;
        wait(5, SC_NS);
        a.write(7);
        wait(1, SC_NS);
        cout << "later " << c.read() << endl;
    }
    SC_CTOR(TB) { SC_THREAD(run); }
};
int sc_main(int argc, char* argv[]) {
    sc_signal<int> a, b, c;
    Adder dut("dut"); TB tb("tb");
    dut.a(a); dut.b(b); dut.c(c);
    tb.a(a); tb.b(b); tb.c(c);
    sc_start();
    return 0;
}
```

Output:

```text
now 0
d1 0
d2 5
later 10
```

| Time/delta | What happens | Committed a,b,c after update |
|---|---|---|
| 0/d0 | TB writes 2 and 3; initial adder reads 0,0 | 2,3,0 |
| 0/d1 | Adder reads 2,3 and requests c=5; TB still reads old c=0 | 2,3,5 |
| 0/d2 | TB reads c=5 | 2,3,5 |
| 5 ns | TB requests a=7; following delta triggers adder | 7,3,10 after settling |
| 6 ns | TB reads 10 | 7,3,10 |

One delta may not be enough to settle a chain of combinational processes. Sensitivity to both inputs does not require two executions if both change in the same update phase.

`name()` returns the module's hierarchical instance name (p. 7). A thread that prints it once and returns prints once, even if the simulation continues.

### 1.2 Bit vectors and native values (p. 4)

`sc_bv<W>` is a two-state bit vector; `sc_uint<W>` and `sc_int<W>` represent fixed-width unsigned and signed integers. Index 0 is the least significant bit.

```cpp
sc_bv<5> positions = "01101";
sc_bv<5> mask = "00111"; // same low five bits as the lecture mask
sc_bv<5> active = positions & mask;
cout << active << endl;
cout << active.and_reduce() << endl;
positions.range(3,2) = "00";
cout << positions << endl;
positions[2] = true;
cout << positions << endl;
```

Output: `00101`, `0`, `00001`, `00101` (one per line). `and_reduce()` is 1 only when every bit is 1. The slide uses a six-bit mask with a five-bit vector; the exercise uses equal widths to avoid a width-mismatch diagnostic or ambiguity in library-specific behavior.

### 1.3 Simulation time and tracing (pp. 9–14)

`sc_time(5, SC_NS)` represents a duration; `sc_time_stamp()` reports the current simulated time. The lecture's default resolution is 1 ps. Set a custom resolution once, before constructing time objects or starting simulation. `sc_start()` runs until completion/quiescence or a stop; `sc_start(duration)` requests a bounded run of that duration, not an absolute timestamp.

```cpp
// In sc_main, with no sc_stop or exception and normal run-to-time behavior:
sc_start(5, SC_NS);
cout << sc_time_stamp() << endl; // 5 ns
sc_start(2, SC_NS);
cout << sc_time_stamp() << endl; // 7 ns
```

For bounded runs, be careful about events exactly at the run boundary; do not assume they have all executed merely because the timestamp has reached the boundary.

VCD tracing records value changes for waveform inspection, not each C++ statement:

```cpp
sc_trace_file* tf = sc_create_vcd_trace_file("trace");
sc_trace(tf, a, "a");
sc_trace(tf, c, "c");
sc_start(20, SC_NS);
sc_close_vcd_trace_file(tf);
```

Lecture 2 p. 9 shows a signal read as 10 but includes omitted code between assignment and print. Without an intervening update phase, the read would still return its old value. Lecture 6 p. 15 makes this explicit.

---

## 2. Lecture 3 — Concurrency and event scheduling

**Slides: pp. 2–18.**

### 2.1 Threads and time (pp. 2–9)

`SC_THREAD(f)` registers a thread. Its ordinary local variables and execution position survive `wait()`. A normal return terminates it. `wait(3, SC_NS)` suspends this thread until 3 ns later. `wait(event)` suspends until an event occurs; plain `wait()` uses static sensitivity.

**Worked example 2 — parallel waits**

```cpp
void A() { cout << "A0\n"; wait(4,SC_NS); cout << "A4\n"; }
void B() { cout << "B0\n"; wait(2,SC_NS); cout << "B2\n";
           wait(3,SC_NS); cout << "B5\n"; }
```

Assuming A then B initially: `A0 B0 B2 A4 B5` (one per line). B's second wait ends at 5 ns, not 3 ns. A0 and B0 can appear in either order without a stated scheduler order. Time progresses 0 → 2 → 4 → 5 ns, not by summing both threads' delays.

**Lecture wiper/blinker example (p. 5):** both threads execute actions and wait 99 ms. Wiper moves left and blinker becomes true at 0 ms; right/false at 99 ms; left/true at 198 ms. The two actions share a time axis. Neither C++ action automatically adds simulated time.

### 2.2 Immediate, delta, and timed notifications (pp. 10–13)

| Call | Effect |
|---|---|
| `e.notify()` | Immediate notification in the current evaluation phase |
| `e.notify(SC_ZERO_TIME)` | Notify in the delta notification phase; waiting processes execute in a subsequent delta at the same time |
| `e.notify(5,SC_NS)` | Schedule an event 5 ns in the future |
| `wait(e)` | Resume only when e occurs after the wait is armed |
| `wait(SC_ZERO_TIME)` | Yield and resume in the next delta, no time advance |

**Worked example 3 — lost event (p. 12)**

```cpp
sc_event e;
void A() { e.notify(); cout << "sent\n"; }
void B() { wait(e); cout << "received\n"; }
```

If A executes first: `sent` only. B misses the event and never receives another notification. If B executes first: B waits, A notifies and prints `sent`, then B prints `received`, all at 0 ns. A's print precedes B's print because notification does not preempt the caller.

Replace `e.notify()` with `e.notify(SC_ZERO_TIME)` and both initial execution orders produce `sent`, then `received` at 0 ns in a later delta. The event is still not a stored flag: a receiver that begins waiting after delivery can miss it.

**Worked example 4 — hidden forever loop (p. 13)**

```cpp
sc_event ea, eb;
void A() { while(true) { ea.notify(); wait(eb); } }
void B() { while(true) { eb.notify(); wait(ea); } }
void C() { wait(1,SC_NS); cout << "C\n"; }
```

Assume A → B → C initially. A's first notification is lost, A waits for eb, B notifies eb and waits for ea, C waits for 1 ns. Then A wakes B, B wakes A, and so on. The runnable queue never drains; time stays at 0 ns and C never prints. This is a zero-time livelock, not a state in which both A and B are permanently blocked. Replacing both notifications with `SC_ZERO_TIME` allows delta cycles to advance but still prevents time advancing. Positive delays or a bounded protocol break the cycle.

### 2.3 One pending notification per sc_event (pp. 14–16)

For a given `sc_event`, only the earliest pending delayed notification is retained. A delta notification takes precedence over positive-time ones. `cancel()` cancels a pending timed/delta notification, not a notification already delivered.

**Worked example 5 — lecture notification sequence**

```cpp
sc_event action;
action.notify(20,SC_MS);
action.notify(1.5,SC_NS);
action.notify(1.5,SC_NS);
action.notify(3,SC_NS);
action.notify(SC_ZERO_TIME);
action.notify(1,SC_SEC);
action.cancel();
action.notify(3,SC_US);
```

Assume all calls occur in the same process segment at 0 ns, with no intervening yield.

| Statement | Pending notification |
|---|---|
| 20 ms | 20 ms |
| 1.5 ns | 1.5 ns replaces 20 ms |
| 1.5 ns again | unchanged |
| 3 ns | unchanged (later) |
| zero | next delta at 0 ns |
| 1 s | unchanged |
| cancel | none |
| 3 us | 3 us |

Only one event is delivered, at 3 us (3000 ns). The calls themselves do not advance time.

### 2.4 Event lists and timeout (pp. 17–18)

`wait(e1 | e2)` wakes on either event; `wait(e1 & e2)` requires both events after the wait begins, not necessarily simultaneously. `wait(t,e)` or `wait(t,e1 | e2)` wakes on the specified condition or the timeout, whichever occurs first. Events have no Boolean value; `if (e1)` is invalid. If the elapsed time equals the timeout, a real event may also have happened at the deadline; elapsed time alone cannot distinguish a tie.

**Worked example 6 — AND, OR and timeout**

```cpp
sc_event e1, e2;
void send() {
    wait(2,SC_NS); e1.notify();
    wait(3,SC_NS); e2.notify();
}
void R1() { wait(e1 | e2); cout << "OR " << sc_time_stamp() << '\n'; }
void R2() { wait(e1 & e2); cout << "AND " << sc_time_stamp() << '\n'; }
void R3() { wait(sc_time(3,SC_NS), e2); cout << "timeout " << sc_time_stamp() << '\n'; }
```

```text
OR 2 ns
timeout 3 ns
AND 5 ns
```

A second `wait(e1 & e2)` begun at 3 ns would not count the earlier e1 at 2 ns.

---

## 3. Lecture 4 — Processes and dynamic sensitivity

**Slides: pp. 2–12.**

### 3.1 Traffic light handshake (pp. 3–5)

Adapted directly from the lecture; assume valid commands are supplied and no other timed processes are present.

```cpp
sc_event sigs_off, red_on, red_is_on, red_is_off;
void sig_ctrl() {
    char dir;
    bool did_red = false;
    wait(SC_ZERO_TIME);
    while (true) {
        cin >> dir;
        switch(dir) {
            case 'R':
                sigs_off.notify(); red_on.notify();
                wait(red_is_on); did_red = true; break;
            case 'F':
                sigs_off.notify();
                if (did_red) wait(red_is_off);
                did_red = false; break;
        }
    }
}
void red_sig() {
    while (true) {
        wait(red_on); wait(3,SC_MS);
        cout << "Red light is turned on!\n";
        red_is_on.notify();
        wait(sigs_off); wait(10,SC_MS);
        cout << "Red light is turned off.\n";
        red_is_off.notify();
    }
}
```

Both functions are registered with `SC_THREAD`. The controller's initial delta wait ensures the red-light thread has armed `wait(red_on)` before the first request. `did_red` prevents waiting for an off acknowledgment when no red light was enabled.

**Worked example 7 — input R, F, R, F**

| Time | Controller | Red-light process | Output / flag |
|---|---|---|---|
| 0/d0 | initial delta wait | waits red_on | did_red=false |
| 0/d1 | R: sends off then on, waits red_is_on | receives on; waits 3 ms | none |
| 3 ms | receives ack, sets true; reads F; sends off; waits off ack | prints on, notifies ack, waits off; then waits 10 ms | ON, true |
| 13 ms | receives off ack, sets false; reads next R | prints off, notifies ack, waits on; then waits 3 ms | OFF |
| 16 ms | reads F after on ack | prints on, then begins 10 ms off delay | ON |
| 26 ms | receives off ack | prints off, waits on | OFF, false |

Output timestamps: 3, 13, 16, 26 ms. `cin` is host blocking I/O, not a SystemC timed wait, so real typing time does not advance simulation. The original infinite input loop does not handle EOF; the trace stops after the stated commands, not necessarily the entire simulator.

**Important repair question:** with input `R,R`, the second R sends `sigs_off`, making red_sig runnable, but `red_on` is sent before it can return to `wait(red_on)`. At 13 ms red_sig reports off, then waits for red_on; the controller waits for red_is_on. Both are stuck. One possible repair is to wait for `red_is_off` before sending another `red_on` when `did_red` is true, or ignore redundant R commands.

### 3.2 SC_THREAD vs. SC_METHOD (pp. 6–8, 11)

| Feature | SC_THREAD | SC_METHOD |
|---|---|---|
| Initial execution | Normally at initialization | Normally at initialization |
| Resume behavior | Continues after wait | Re-enters function from beginning |
| Suspension | `wait(...)` allowed | Cannot suspend or use blocking calls that wait |
| Local variables | Survive suspension while in scope | Recreated on each invocation unless static |
| Dynamic sensitivity | `wait(...)` | `next_trigger(...)` |
| Static sensitivity | `sensitive` + `wait()` | `sensitive` after registration |

`dont_initialize()` disables the default initial invocation. `next_trigger()` with no arguments restores static sensitivity. A dynamic trigger overrides static sensitivity for the next invocation. Multiple `next_trigger` calls in one invocation: the last one wins. Unlike `wait()`, `next_trigger()` does not stop the current invocation.

**Worked example 8 — local vs. member state**

```cpp
int member = 0;
void method() { // SC_METHOD, sensitive << e; no dont_initialize()
    int local = 0;
    cout << ++local << ' ' << ++member << '\n';
}
void stim() {
    wait(2,SC_NS); e.notify();
    wait(2,SC_NS); e.notify();
}
```

```text
1 1   // 0 ns
1 2   // 2 ns
1 3   // 4 ns
```

For a thread with `int local=0; while(true){cout << ++local; wait(e);}`, the local prints 1, 2, 3 instead. With `dont_initialize()` on the method, only `1 1` at 2 ns and `1 2` at 4 ns appear.

**Worked example 9 — next_trigger override**

```cpp
int n = 0;
void m() { // SC_METHOD, sensitive << e;
    cout << ++n << " @ " << sc_time_stamp() << '\n';
    if (n == 1) {
        next_trigger(3,SC_NS);
        next_trigger(5,SC_NS);
    } else {
        next_trigger();
    }
}
void stim() { wait(2,SC_NS); e.notify(); wait(6,SC_NS); e.notify(); }
```

Output: `1 @ 0 s`, `2 @ 5 ns`, `3 @ 8 ns` (zero-time formatting can differ). The 2 ns notification is ignored because the method is dynamically sensitive to a 5 ns timeout. The 3 ns timeout was replaced, not accumulated. After the second invocation, static sensitivity is restored.

### 3.3 Gas station (pp. 9–11)

Lecture architecture: `attendant` is a method statically sensitive to request1/request2. customer1 is a thread sensitive to tank_full; customer2 is another thread. Customer1 sets its tank empty, notifies its request, calls `wait()` using static sensitivity, and rechecks the tank. The attendant sets filling, uses `next_trigger(FILL_TIME)`, and returns. At the next invocation, it finishes filling and schedules `tank_full.notify(SC_ZERO_TIME)`.

The lecture omits some state updates and customer2's implementation. Do not invent a unique output for the full slide. Here is a complete single-customer adaptation of the relevant behavior:

```cpp
sc_event request1, tank_full;
bool filling = false;
int tank1 = 0;
void attendant() { // SC_METHOD, sensitive << request1; dont_initialize();
    if (!filling) {
        filling = true;
        cout << "start\n";
        next_trigger(4,SC_NS);
    } else {
        tank1 = 1;
        filling = false;
        tank_full.notify(SC_ZERO_TIME);
        cout << "full\n";
    }
}
void customer1() { // SC_THREAD, sensitive << tank_full;
    wait(SC_ZERO_TIME);
    do { request1.notify(); wait(); } while(tank1 == 0);
    cout << "leave\n";
}
```

Output: `start` at 0 ns, `full` at 4 ns, `leave` at 4 ns in a later delta. `dont_initialize()` prevents an unsolicited filling operation at time zero. `wait()` on the customer uses its declared static sensitivity. The flag/tank state matters because a shared notification does not identify which customer was served.

### 3.4 sc_event_queue (p. 12)

Unlike `sc_event`, `sc_event_queue` retains multiple notifications, even multiple notifications at the same timestamp (delivered in separate delta cycles). Immediate notification without a time argument is not supported. A consumer can wait on `queue.default_event()`.

**Worked example 10 — exact lecture schedule**

```cpp
sc_event_queue action;
// sender segment at time 0
sc_time now1 = sc_time_stamp();
action.notify(20,SC_NS); action.notify(10,SC_NS);
action.cancel_all();
action.notify(8,SC_NS); action.notify(1.5,SC_NS);
action.notify(SC_ZERO_TIME); action.notify(SC_ZERO_TIME);
action.notify(12,SC_NS);
sc_time now2 = sc_time_stamp();
// Separate initialized observer:
// while(true) { wait(action.default_event()); cout << sc_time_stamp() << '\n'; }
```

Observer output times: `0, 0, 1.5, 8, 12 ns` (two different deltas at time zero). `now2 - now1 = SC_ZERO_TIME`: notification calls schedule work; they do not wait. `cancel_all()` removes both 20 ns and 10 ns entries.

---

## 4. Lecture 6 — Channels and signals

**Slides: pp. 2–18.**

### 4.1 Mutex and semaphore (pp. 3–7)

| Channel | Blocking acquire | Nonblocking acquire | Release |
|---|---|---|---|
| `sc_mutex m` | `m.lock()` | `m.trylock()` | `m.unlock()` |
| `sc_semaphore s(2)` | `s.wait()` | `s.trywait()` | `s.post()` |

Success returns 0; a failed try operation returns -1. A mutex has an owner, and other processes cannot unlock it successfully. A semaphore counts available tokens, has no ownership requirement, and its initial count is not a hard maximum. Waiting for time while holding a resource does not release it. `s.get_value()` is the available token count. A blocking acquire may suspend the caller; use it in threads, not a method that might block.

**Worked example 11 — mutex timing**

```cpp
sc_mutex m;
void A() {
    m.lock(); cout << "A start\n";
    wait(5,SC_NS); cout << "A end\n"; m.unlock();
}
void B() {
    wait(1,SC_NS);
    cout << m.trylock() << '\n'; // known to fail in this trace
    m.lock(); cout << "B start\n";
    wait(3,SC_NS); cout << "B end\n"; m.unlock();
}
```

| Time | Output | Owner / action |
|---|---|---|
| 0 | A start | A |
| 1 | -1 | B blocks on lock() |
| 5 | A end, B start | A releases, B acquires |
| 8 | B end | B releases |

If two contenders become runnable at the same time, do not assume FIFO fairness. If the same process locks again, `sc_mutex` treats it as already owning the mutex; it is not a recursive lock with an acquisition-depth counter.

**Worked example 12 — three threads, two semaphore tokens**

```cpp
sc_semaphore sem(2);
void A() { sem.wait(); wait(5,SC_NS); sem.post(); }
void B() { sem.wait(); wait(3,SC_NS); sem.post(); }
void C() { sem.wait(); cout << "C start " << sc_time_stamp() << '\n';
           wait(4,SC_NS); sem.post(); }
```

Assume A,B,C initially. At 0 ns, A and B acquire both tokens (count=0), C blocks. At 3 ns B posts, C acquires (count briefly 1, then 0) and prints `C start 3 ns`. At 5 ns A posts (count=1); at 7 ns C posts (count=2). With a different initial order, C might start at 0 ns. The lecture's multiport RAM uses separate semaphores for 3 read ports and 2 write ports; these limits do not themselves enforce read/write ordering to the same address.

### 4.2 FIFO (pp. 8–9)

`sc_fifo<T> f("f", depth)` has default depth 16 when unspecified. `write` blocks if full; `read` blocks if empty. `nb_write` and `nb_read(T&)` return a Boolean immediately. `num_free()` and `num_available()` report space and readable data. FIFO visibility is synchronized with the update phase: writes during evaluation are not immediately readable by another read in that same delta, and a just-freed slot is not immediately reusable for writes in that delta.

**Worked example 13 — FIFO full and empty, with delta visibility**

```cpp
sc_fifo<int> f("f",1);
void producer() {
    f.write(10); cout << "W10\n";
    f.write(20); cout << "W20\n";
}
void consumer() {
    wait(2,SC_NS);
    cout << "R" << f.read() << '\n';
    wait(1,SC_NS);
    cout << "R" << f.read() << '\n';
}
```

Output: `W10` at 0 ns, `R10` at 2 ns, `W20` at 2 ns in a later delta, `R20` at 3 ns. The producer's second write blocks until the read has freed a slot and the channel update notifies the writer.

**Worked example 14 — nonblocking read in the same delta**

```cpp
// Single thread; initially empty depth-2 FIFO.
int x = -1;
f.nb_write(7);
cout << f.nb_read(x) << ' ' << x << '\n';
wait(SC_ZERO_TIME);
cout << f.nb_read(x) << ' ' << x << '\n';
```

Assuming C++17 left-to-right evaluation of the chained stream operations and default numeric bool printing: `0 -1`, then `1 7`, at the same simulation time. For older C++ standards, use separate statements (`bool ok = f.nb_read(x); cout << ok << ...`) for an unambiguous trace. Unlike `sc_signal`, a FIFO preserves separate accepted writes in order. In a Kahn-style network (p. 9), `y.write(kA*a.read()+kB*b.read())` may block on either input or on output capacity; do not assume C++ evaluates the two read operands in a particular order.

### 4.3 sc_signal update mechanism (pp. 11–16)

**Worked example 15 — lecture p. 15**

```cpp
int cnt;
string msg;
sc_signal<int> cnt_sig;       // initial 0
sc_signal<string> msg_sig;    // initial empty string
// Inside a thread:
cnt_sig.write(10); msg_sig.write("Hi");
cnt = 11; msg = "Who";
cout << cnt << ' ' << cnt_sig.read() << '\n';
cout << msg << ':' << msg_sig.read() << '\n';
wait(SC_ZERO_TIME);
cnt_sig.write(cnt); cnt = 20;
cout << cnt << ' ' << cnt_sig.read() << '\n';
cout << msg << ':' << msg_sig.read() << '\n';
```

```text
11 0
Who:
20 10
Who:Hi
```

All prints are at the same simulation time. At the final update, cnt_sig becomes 11, not 20, because `.write(cnt)` captured the value of cnt at the time of the call.

**Worked example 16 — last write wins, unchanged signal**

```cpp
// One writer, s initially 0, observer method sensitive << s; dont_initialize().
s.write(4); s.write(8); s.write(0);
wait(SC_ZERO_TIME);
cout << s.read() << '\n';
s.write(3); s.write(7);
wait(SC_ZERO_TIME);
cout << s.read() << '\n';
```

The thread prints 0, then 7. No value-change notification occurs after the first batch because the final new value equals the old value. The observer is triggered once by the update to 7. Do not count every `write()` as an event.

**Worked example 17 — shift register**

Lecture p. 11 motivates deferred updates using four registers. Assume one clock-triggered method, initial q1=q2=q3=q4=0, and each input value stable before its rising edge.

```cpp
void shift() {
    q1.write(data.read());
    q2.write(q1.read());
    q3.write(q2.read());
    q4.write(q3.read());
}
// SC_METHOD(shift); sensitive << clk.pos(); dont_initialize();
```

| Edge | Data | q1 | q2 | q3 | q4 (after update) |
|---|---:|---:|---:|---:|---:|
| initial | - | 0 | 0 | 0 | 0 |
| 1 | 9 | 9 | 0 | 0 | 0 |
| 2 | 7 | 7 | 9 | 0 | 0 |
| 3 | 5 | 5 | 7 | 9 | 0 |
| 4 | 3 | 3 | 5 | 7 | 9 |

With plain C++ variables and forward assignments `q1=data; q2=q1; ...`, all become the current input in one invocation. Reverse assignment can work in one sequential function, but multiple independent processes using ordinary shared variables are order-dependent.

### 4.4 Resolved signals and edge events (pp. 16–18)

Default `sc_signal<T>` normally enforces a single writer; do not infer that different processes may freely write it at different deltas. Writer policies exist, but use `sc_signal_resolved` for multiple four-state scalar drivers or `sc_signal_rv<W>` for vectors.

| A / B | 0 | 1 | X | Z |
|---|---|---|---|---|
| 0 | 0 | X | X | 0 |
| 1 | X | 1 | X | 1 |
| X | X | X | X | X |
| Z | 0 | 1 | X | Z |

**Worked example 18 — bus resolution**

Assume A and B are persistent drivers of one resolved signal and values below are committed after updates.

| Time | A drives | B drives | Resolved |
|---|---|---|---|
| 0 ns | Z | 0 | 0 |
| 2 ns | 1 | 0 | X |
| 4 ns | 1 | Z | 1 |
| 6 ns | Z | Z | Z |

For `sc_logic`, a change **to** 1 (including X→1 and Z→1) triggers the positive-edge event; a change to 0 triggers the negative-edge event. `sc_signal<bool>` has ordinary Boolean edge events. Generic `sc_signal<int>` has value-change events but no bool/logic-specific positive-edge interface. `s.event()` indicates a value-change event in the current activation delta (from the preceding update), not whether s is nonzero. If multiple signals trigger a method, checking each `.event()` can identify the changed signals.

---

## 5. Lecture 7 — Interfaces, ports, and exports

**Slides: pp. 2–24.**

### 5.1 Abstract class and polymorphism (pp. 2–7)

A pure virtual function (`virtual ... = 0`) defines a contract. An abstract class cannot be instantiated directly, but pointers and references to it can refer to derived objects. An ordinary virtual function may have an implementation. A SystemC interface defines available operations; a channel implements those operations. `sc_channel` (hierarchical) and `sc_prim_channel` (primitive) are the channel base types discussed in the lecture. Replacing one channel with another that implements the same interface can preserve module code.

**Worked example 19 — same API, different implementation**

```cpp
struct mem_if : virtual sc_interface {
    virtual void write(int v) = 0;
    virtual int read() = 0;
};
struct Fast : sc_prim_channel, mem_if {
    int v = 0;
    void write(int x) override { v = x; }
    int read() override { return v; }
};
struct Slow : sc_prim_channel, mem_if {
    int v = 0;
    void write(int x) override { wait(4,SC_NS); v = x; }
    int read() override { wait(2,SC_NS); return v; }
};
// Create Fast fast; Slow slow; during elaboration.
void test(mem_if& mem) {
    mem.write(7);
    int x = mem.read();
    cout << x << " @ " << sc_time_stamp() << '\n';
}
// One SC_THREAD, starting at 0: test(fast); test(slow);
```

Output values: 7 at 0 ns, then 7 at 6 ns. Channel calls execute in the calling process; Slow's wait suspends that process. It does not automatically create a new process. This is an illustrative adaptation of the lecture's architectural vs. RTL memory interface example.

### 5.2 FIFO and signal interfaces (pp. 8–10)

| Interface | Key operations | Data direction relative to a module using the port |
|---|---|---|
| `sc_fifo_in_if<T>` | `read`, `nb_read`, `num_available`, `data_written_event` | Channel → module |
| `sc_fifo_out_if<T>` | `write`, `nb_write`, `num_free`, `data_read_event` | Module → channel |
| `sc_signal_in_if<T>` | `read`, `event`, `value_changed_event` | Signal → module |
| `sc_signal_inout_if<T>` | Above plus `write` | Read and/or write |

FIFO writers wait for **data read** (space becomes available). Readers wait for **data written**. Signal reads return the committed value; FIFO reads consume entries. The signal output interface is represented by `sc_signal_inout_if` in the lecture.

### 5.3 Port binding and data direction (pp. 11–13, 19)

`sc_port<IF>` is a proxy for accessing an implementation of IF. It is not itself the data storage, and a generic port is not literally a raw pointer or a subclass of IF. It provides pointer-like access to the bound interface.

```cpp
sc_port<sc_fifo_in_if<int>> in;
sc_port<sc_fifo_out_if<int>> out;
// Binding during elaboration:
a.out(fifo); b.in(fifo); // by name
// Or, if the modules each have only one port, in registration order:
a(fifo); b(fifo);
// During simulation:
out->write(8);
int x = in->read();
```

**Exam drawing rule:** `A.p(B)` says what is connected, not the data direction. Look up `p`'s declaration: `in_if` means B → A; `out_if` means A → B. For a parent and child with matching input ports, data enters through the parent and reaches the child; output ports lead outward. Arrows in these diagrams represent payload flow, not the direction of function calls or event notifications.

**Worked example 20 — port output trace**

```cpp
// P has sc_port<sc_fifo_out_if<int>> out;
// C has sc_port<sc_fifo_in_if<int>> in;
// Parent: sc_fifo<int> f("f",2); p.out(f); c.in(f);
// P's thread:
out->write(4); out->write(6);
// C's thread:
int a = in->read();
int b = in->read();
cout << a << ' ' << b << ' ' << a+b << '\n';
```

Output `4 6 10` at 0 ns after FIFO update(s), regardless of initial thread ordering. Draw: `P --out--> [f] --in--> C`. The consumer blocks if it reaches read before the FIFO becomes readable.

### 5.4 Video Mixer (pp. 14–19): reconstruct the block diagram

Submodule declarations (simplified from p. 15):

```cpp
// RGB2YCrCb
sc_port<sc_fifo_in_if<RGB_frame>> rgb_pi;
sc_port<sc_fifo_out_if<YCrCb_frame>> ycrcb_po;
// YCrCb_Mixer
sc_port<sc_fifo_in_if<float>> K_pi;
sc_port<sc_fifo_in_if<YCrCb_frame>> a_pi, b_pi;
sc_port<sc_fifo_out_if<YCrCb_frame>> y_po;
```

Parent `Video_Mixer` has input ports `dvd_pi`, `control`; output ports `video_po`, `state`; local FIFOs `K`, `rgb_graphics`, `ycrcb_graphics`; and instances `Rgb2YCrCb1`, `Ycrcb_mixer1`.

```cpp
Rgb2YCrCb1.rgb_pi(rgb_graphics);
Rgb2YCrCb1.ycrcb_po(ycrcb_graphics);
Ycrcb_mixer1.K_pi(K);
Ycrcb_mixer1.a_pi(dvd_pi);
Ycrcb_mixer1.b_pi(ycrcb_graphics);
Ycrcb_mixer1.y_po(video_po);
```

| Binding | Data flow |
|---|---|
| rgb_pi(rgb_graphics) | rgb_graphics → RGB2YCrCb |
| ycrcb_po(ycrcb_graphics) | RGB2YCrCb → ycrcb_graphics |
| K_pi(K) | K → mixer |
| a_pi(dvd_pi) | Parent input dvd_pi → mixer |
| b_pi(ycrcb_graphics) | ycrcb_graphics → mixer |
| y_po(video_po) | mixer → parent output video_po |

```text
                  Video_Mixer (parent)
+------------------------------------------------------------------+
| control ---> [mixer_thread] ---> [K FIFO] ---------+               |
|                    |                              v K_pi          |
|                    +----> state              +------------+       |
| dvd_pi ------------------------------------->| a_pi       |       |
|                                              | YCrCb      |       |
| [rgb_graphics] --> [RGB2YCrCb] --> [ycrcb_    | Mixer      |       |
|    FIFO           rgb_pi ycrcb_po   graphics]→| b_pi  y_po |------>| video_po
|                                     FIFO     +------------+       |
+------------------------------------------------------------------+
```

The slides do not show the producer of `rgb_graphics`; do not add an unsupported source. P. 17 shows by-name binding. P. 18 uses dynamically allocated module pointers and positional binding:

```cpp
(*Rgb2YCrCb1ptr)(rgb_graphics, ycrcb_graphics);
(*Ycrcb_mixer1ptr)(K, dvd_pi, ycrcb_graphics, video_po);
```

**Worked example 21 — control flow (p. 19)**

```cpp
switch(control->read()) {
    case MOVIE: K.write(0.0f); break;
    case MENU:  K.write(1.0f); break;
    case FADE:  K.write(0.5f); break;
    default:    state->write(ERROR); break;
}
```

If the switch is executed four times for MOVIE, FADE, MENU, and an invalid command, with all input tokens available in sequence and no output blocking, K receives `0.0, 0.5, 1.0` and state receives `ERROR`. No K token is produced for the invalid command. `control->read()` and `state->write()` access bound interfaces; `K.write()` accesses a local channel directly. The omitted mixer algorithm does not specify an exact output pixel formula, so only the control tokens and wiring can be traced from these slides.

### 5.5 sc_export (pp. 20–24)

A port consumes an interface; an export exposes an interface implementation (typically an internal channel) to other modules. The export itself does not generate data or automatically copy a channel.

```cpp
SC_MODULE(Source) {
    sc_fifo<int> f;
    sc_export<sc_fifo_in_if<int>> exposed;
    void run() { f.write(9); }
    SC_CTOR(Source) : f("f",2) {
        exposed(f);
        SC_THREAD(run);
    }
};
SC_MODULE(Sink) {
    sc_port<sc_fifo_in_if<int>> in;
    void run() { cout << in->read() << '\n'; }
    SC_CTOR(Sink) { SC_THREAD(run); }
};
// In parent/sc_main: Source s("s"); Sink k("k");
// k.in(s.exposed); sc_start();
```

The sink prints 9 at 0 ns after the FIFO update. Data path:

```text
[Source: run → internal f → export exposed] → [Sink: in → run]
```

The external module can read using the exposed input interface but cannot call `write()` through it. This is the IP encapsulation motivation from p. 21. Direct submodule-to-submodule connection normally uses a local channel or a port bound to an export; processes in the same module can communicate through events or local channels.

**Worked example 22 — clock generator export (p. 23)**

```cpp
sc_export<sc_signal_in_if<bool>> clock_xp;
sc_signal<bool> oscillator;
// Constructor: clock_xp(oscillator); oscillator.write(false);
// SC_METHOD(clock_method); // default initialization
void clock_method() {
    oscillator.write(!oscillator.read());
    next_trigger(10,SC_NS);
}
```

The slide uses `sc_export<sc_signal<bool>>`; the version above exposes the read-only interface explicitly. Assume no other writers. After each update:

| Time (ns) | oscillator |
|---:|---:|
| 0 | 1 |
| 10 | 0 |
| 20 | 1 |
| 30 | 0 |
| 40 | 1 |

Period = 20 ns; frequency = 50 MHz; duty cycle = 50%. `next_trigger` schedules another invocation; it does not suspend the current one.

---

## 6. Lecture 8 — Bus architecture

**Slides: pp. 2–22.** This lecture contains diagrams and architectural concepts rather than SystemC programs. Practice arbitration traces, timing diagrams, and latency/throughput calculations. The numerical examples below use explicitly defined policies, not unspecified slide timing constants.

### 6.1 Terminology, implementation, and topology (pp. 2–9, 17–19)

A master initiates a transaction; a slave responds to an addressed transaction. A decoder maps addresses to targets; an arbiter chooses which requester obtains a contested bus; a bridge connects different buses. Read data can flow slave → master even though the master initiates the transaction.

Tri-state buses share wires using 0,1,Z drivers; conflicting 0/1 drivers resolve to X in four-state simulation. Lecture trade-offs: fewer wires/area versus power, delay and debug challenges. A mux bus selects a driver explicitly. Centralized arbitration has an arbiter; the daisy-chain example (p. 8) passes a grant downstream if an upstream component does not consume it. Distributed arbitration uses component IDs and wired logic rather than a central arbiter. Read signal polarity from the diagram: bars over BRQST/BBUSY indicate active-low signals; the exact slide waveform uses a schematic busy pulse, so do not infer an unstated protocol from its level alone.

**Worked example 23 — address decoder**

Assume a byte-addressed bus with RAM `0x0000–0x0FFF`, UART `0x1000–0x10FF`, unmapped elsewhere. RAM/UART local address = global address minus region base.

| Request | Decoded target | Local address |
|---|---|---|
| write 0x0034 | RAM | 0x0034 |
| read 0x1008 | UART | 0x0008 |
| read 0x1100 | No target | Error/unmapped |

The arbiter decides **which master** proceeds; the decoder decides **which slave** receives its address.

### 6.2 Arbitration (pp. 7–9)

Fixed priority can starve low-priority masters; round-robin rotates priority among served requesters; TDMA assigns time slots. Preemptive arbitration may interrupt an existing transfer under its protocol; non-preemptive arbitration waits for release. Dynamic/hybrid policies combine different scheduling rules.

**Worked example 24 — fixed priority versus round-robin**

Assume all requests sampled once per slot, each grant consumes one slot; master IDs 0–3, priority 0 highest. Round-robin starts at 0 and searches circularly from the index after the last granted master. A no-request slot does not change the pointer.

| Slot | Request set | Fixed grant | RR grant | RR next pointer |
|---|---|---|---|---|
| 0 | 0,1,3 | 0 | 0 | 1 |
| 1 | 0,1,3 | 0 | 1 | 2 |
| 2 | 0,3 | 0 | 3 | 0 |
| 3 | 1,2 | 1 | 1 | 2 |
| 4 | none | none | none | 2 |
| 5 | 0,2,3 | 0 | 2 | 3 |

Illustrative C++ arbiter:

```cpp
int next = 0;
int grant(unsigned req) {
    for (int k=0; k<4; ++k) {
        int i = (next+k)%4;
        if (req & (1u<<i)) { next=(i+1)%4; return i; }
    }
    return -1;
}
```

Trace `grant(0b1011), grant(0b1011), grant(0b1001), grant(0b0110)` → 0,1,3,1. The pointer is updated only upon a grant. In a real bus the update may instead be associated with transaction completion; state the chosen rule.

### 6.3 Asynchronous, synchronous, and pipelined transfers (pp. 10–13)

Asynchronous read (slide p. 10): master places address and asserts master-ready; slave decodes, places data and asserts slave-ready; master captures data and deasserts master-ready; slave removes ready/data after the handshake. No fixed shared clock determines the response time. Synchronous bus timing is defined by clock edges; the slide shows address preceding valid data. Pipelined transfer overlaps address for a later request with data for an earlier request.

**Worked example 25 — pipeline timing**

Assume a separate one-cycle address phase and one-cycle data phase, no stalls, cycle length 10 ns, three requests ready at start, and arbitration already completed.

| Cycle interval | Nonpipelined | Pipelined address | Pipelined data |
|---|---|---|---|
| 0–10 ns | A1 | A1 | — |
| 10–20 ns | D1 | A2 | D1 |
| 20–30 ns | A2 | A3 | D2 |
| 30–40 ns | D2 | — | D3 |
| 40–50 ns | A3 | — | — |
| 50–60 ns | D3 | — | — |

Nonpipelined total 60 ns; pipelined total 40 ns. First transfer latency remains 20 ns; steady-state pipeline throughput becomes one transfer per 10 ns. For N transfers under these assumptions, time is `2*N*T` versus `(N+1)*T`. The lecture p. 12 shows the same A2/D1 overlap, not a claim that all bus protocols have this exact latency.

Burst: multiple data beats for one arbitration. Split: a long-latency slave releases the bus for other masters while its master waits (and the arbiter masks that master until allowed to retry). Out-of-order: transfers may be interleaved/reordered as allowed by the protocol. Broadcast: one source, multiple receivers.

**Worked example 26 — burst and split**

Assume 2 cycles arbitration overhead and one cycle per beat, with no other overhead. Four separate single-beat transfers need 12 cycles; one four-beat burst needs 6 cycles. If a split-capable slave requires long service, the waiting master's transaction need not occupy the bus for its entire service time. Other masters can be served in the meantime. The precise split timing depends on the protocol, so do not infer exact cycle counts without rules.

### 6.4 AMBA and interconnect examples (pp. 14–22)

| Architecture | Lecture emphasis |
|---|---|
| ASB / APB | AMBA 1; APB simple, low power, peripherals |
| AHB | AMBA 2; high performance, pipeline, burst, split, multiple masters in full AHB |
| AHB-Lite | Single master per interface; mux-based, burst support, configurable width |
| AXI | AMBA 3 introduction in the lecture |
| PCI | Shared parallel off-chip bus |
| PCIe | Serial point-to-point links, improved throughput/pin count |
| USB | Host-centered, polled devices in lecture's model, packets with ID/CRC |
| NoC | Routers, links, packet transport |

Full crossbar: independent masters can access different slaves simultaneously if routes/resources permit. Partial crossbar removes some links to save hardware. Multiple AHB-Lite masters require an interconnect layer to arbitrate conflicts and isolate interfaces.

**Worked example 27 — crossbar trace:** Assume independent slave ports, one transaction per slave per cycle, lower master ID wins conflicts. M0→S1, M1→S0, M2→S1 are requested together. M0 and M1 proceed concurrently; M2 waits for S1. On the next slot, assuming M0 is finished and no new contender arrives, M2 proceeds. On a single shared bus only one of these requests proceeds per slot. Do not assume partial crossbar connectivity without seeing the links.

---

## 7. Lecture 9 — Dynamic processes and design hierarchy

**Slides: pp. 2–23.**

### 7.1 Custom constructors (pp. 2–5)

For the lecture's traditional SystemC macro style, use `SC_HAS_PROCESS(M)` with a custom constructor if registering static processes. This is especially useful when constructors have extra arguments or definitions are in `.cpp` files. A robust declaration places the macro in the class; the lecture also illustrates an out-of-class style. Follow your course's installed SystemC version for macro requirements.

```cpp
SC_MODULE(Delay) {
    int ns;
    SC_HAS_PROCESS(Delay);
    Delay(sc_module_name nm, int d) : sc_module(nm), ns(d) {
        SC_THREAD(run);
    }
    void run() {
        wait(ns,SC_NS);
        cout << name() << " " << sc_time_stamp() << '\n';
    }
};
// sc_main: Delay a("a",3), b("b",5); sc_start();
```

Output: `a 3 ns` then `b 5 ns`. Instance construction occurs during elaboration; the process begins only when simulation initializes it.

### 7.2 sc_spawn, sc_bind, value vs. reference (pp. 6–11)

For compatibility with the lecture, define the following before including SystemC:

```cpp
#define SC_INCLUDE_DYNAMIC_PROCESSES
#include <systemc>
```

Static processes are registered during elaboration. `sc_spawn` can create processes during simulation and returns `sc_process_handle`. The default spawned process is a thread. `sc_spawn_options` can select a method or change initialization/sensitivity; use `spawn_method()` for a method (which cannot suspend). The lecture presents `sc_bind` and up to eight arguments in its library context; treat argument limits as version-specific.

```cpp
sc_process_handle h = sc_spawn(sc_bind(&global_fn, arg), "worker");
sc_spawn(&result, sc_bind(&global_fn, sc_ref(x)), "worker2");
sc_spawn(sc_bind(&MyModule::member_fn, this, arg), "worker3");
```

`this` identifies the module object for a member function call. Arguments are copied into the bind object by default; `sc_ref(x)` refers to the original mutable object, and `sc_cref(x)` provides a const reference. Return storage and referenced variables must outlive the spawned process. The child does not preempt the running parent just because it is spawned.

**Worked example 28 — value versus reference, with termination synchronization**

```cpp
void by_value(int v) { cout << "value " << v << '\n'; }
int by_ref(int& v) { ++v; return 2*v; }
void parent() { // SC_THREAD
    int x = 9, result = -1;
    auto a = sc_spawn(sc_bind(&by_value,x), "a");
    auto b = sc_spawn(&result, sc_bind(&by_ref,sc_ref(x)), "b");
    x = 20;
    cout << "parent " << x << '\n';
    if (!a.terminated()) wait(a.terminated_event());
    if (!b.terminated()) wait(b.terminated_event());
    cout << "after " << x << ' ' << result << '\n';
}
```

```text
parent 20
value 9
after 21 42
```

All at 0 ns. a received a copy of 9 at bind time; b sees the original x after the parent's assignment to 20. b may run before or after a, but the final print follows both completions. `terminated()` checks protect against waiting on an event from a child that has already finished. Lecture p. 10 uses a global function with bool const-ref and integer ref, initially true/9: it prints `spawned: 1, 9`, increments the original integer to 10 and returns 0, assuming no modifications before its execution.

### 7.3 Process control (p. 12)

| Handle operation | Effect for tracing |
|---|---|
| `suspend()` | Prevent execution; a trigger can make the suspended process ready for later resume |
| `resume()` | Remove suspension; execute when eligible/ready |
| `disable()` | Ignore sensitivity triggers while disabled |
| `enable()` | Remove disabled condition; do not replay missed events |
| `kill()` | Terminate the process |
| `reset()` | Asynchronously restart the process body (reset semantics) |

Avoid combinations of suspend/disable/reset and simultaneous triggers unless the problem defines the exact timing; corner behavior may depend on the SystemC version. These controls are distinct from ordinary `wait()`.

**Worked example 29 — suspend vs. disable**

Assume worker is already waiting on e before 1 ns; worker prints once after e and returns. Controller has its handle h.

```cpp
wait(1,SC_NS); h.suspend();
wait(1,SC_NS); e.notify();
wait(2,SC_NS); h.resume();
```

The worker becomes ready at 2 ns but executes at 4 ns when resumed. If `suspend/resume` are replaced by `disable/enable`, the notification at 2 ns is ignored; the worker still waits at 4 ns and needs a new event. This example uses an event wait, not a timed wait or complicated reset combination.

### 7.4 SC_FORK and SC_JOIN (pp. 13–14)

The parent spawns several concurrent children and waits until all terminate at `SC_JOIN`. Durations overlap rather than sum. `SC_FORK` uses comma-separated spawn calls as in the lecture.

**Worked example 30 — return values and join time**

```cpp
int job(int delay, int value) {
    wait(delay,SC_NS);
    cout << "done " << value << '\n';
    return value;
}
void parent() { // SC_THREAD
    int a=0,b=0;
    SC_FORK
        sc_spawn(&a, sc_bind(&job,3,10), "A"),
        sc_spawn(&b, sc_bind(&job,7,20), "B")
    SC_JOIN
    cout << "sum " << a+b << " @ " << sc_time_stamp() << '\n';
}
```

```text
done 10       // 3 ns
done 20       // 7 ns
sum 30 @ 7 ns
```

Parent continuation occurs after both children finish, at max(3,7)=7 ns (plus any scheduling deltas, not simulated time). If one child has an infinite loop that never terminates, the join cannot complete. If a child does not yield inside an infinite loop, it may also freeze the entire simulation.

### 7.5 Design hierarchy and allocation (pp. 15–23)

Direct instance: `Car car_i("car_i");`. Indirect instance: `Car* car_ip = new Car("car_i");` (manage lifetime). Both can create the same SystemC hierarchy. Pointer names are not instance names. Direct submodules are members initialized in the constructor initializer list; indirect submodules are allocated through pointers, typically during elaboration. Split header/implementation code can hide implementation and permit forward declarations of pointer types. Do not equate dynamic process creation with arbitrary module creation after elaboration.

```cpp
SC_MODULE(Wheel) {
    void run() { cout << name() << '\n'; }
    SC_CTOR(Wheel) { SC_THREAD(run); }
};
SC_MODULE(Body) {
    Wheel left, right;
    SC_CTOR(Body) : left("wheel_left"), right("wheel_right") {}
};
SC_MODULE(Car) {
    Body body;
    SC_CTOR(Car) : body("body_i") {}
};
// sc_main: Car c("car_i"); sc_start();
```

Output lines `car_i.body_i.wheel_left` and `car_i.body_i.wheel_right`, both at 0 ns; relative order is not guaranteed. Hierarchy uses constructor-supplied names. Direct member initialization order follows C++ member declaration order, not the textual order of the initializer list. This is a useful coding/trace pitfall for hierarchical designs.

---

## 8. Lecture 10 — Utilities, clocks, and data types

**Slides: pp. 3–16.**

### 8.1 Reports and conditional configuration (pp. 3–8)

Severity classes: `SC_INFO`, `SC_WARNING`, `SC_ERROR`, `SC_FATAL`. Actions are separately configurable: `SC_DISPLAY`, `SC_LOG`, `SC_THROW`, `SC_INTERRUPT`, `SC_STOP` (and other supported actions). `set_actions` specifies the action for a severity and/or message ID. `stop_after` establishes a count threshold for a stop action; it is not a promise that earlier errors will be ignored. Reports can throw or terminate under default actions, so subsequent code may not execute. For standard SystemC reporting, the thrown report is `sc_report`; lecture p. 4 uses older/different exception wording. P. 6's `get_cout` is an apparent typo; the count API is `get_count`.

**Worked example 31 — predict display and log**

```cpp
sc_report_handler::set_log_file_name("run.log");
sc_report_handler::set_actions("/demo",SC_INFO,SC_LOG);
sc_report_handler::set_actions("/demo",SC_ERROR,SC_DISPLAY);
SC_REPORT_INFO("/demo","begin");
SC_REPORT_ERROR("/demo","bad data");
cout << sc_report_handler::get_count(SC_ERROR) << '\n';
```

Assume no earlier errors, writable log, and no additional report overrides. `begin` is logged, not displayed by that report action; `bad data` is displayed, and the final cout prints `1`. Actual report headers depend on library formatting. Using the default SC_ERROR action instead may throw before the final cout. `stop_after(SC_ERROR,99)` alone does not suppress that default error action.

`#ifdef DEBUG` includes a block only if the macro is defined at compile time (`-DDEBUG`); `getenv("MyVAR")` reads runtime environment state. Test `value != nullptr` before `strcmp`. For example, with `DEBUG` defined and `MyVAR=Mode1`, both a debug print in the conditional block and a Mode1 print in the runtime branch execute; with neither configured, neither print executes. In bash, use `export MyVAR=Mode1`; the slide's `setenv` is csh-style syntax.

### 8.2 sc_clock (pp. 9–11)

```cpp
sc_clock clk("clk", sc_time(10,SC_NS), 0.3,
             sc_time(2,SC_NS), true);
```

Period=10 ns, high duration=3 ns, low duration=7 ns, first rising edge=2 ns. `posedge_first=false` instead makes the first edge falling, with the initial level high. Default duty cycle 0.5, start time 0, positive edge first.

**Worked example 32 — waveform and edge timestamps**

| Event | Times |
|---|---|
| Rising edges | 2, 12, 22, 32 ns |
| Falling edges | 5, 15, 25, 35 ns |
| Frequency | 100 MHz |

A thread beginning at 0 ns and doing two consecutive `wait(clk.posedge_event())` calls resumes at 2 ns then 12 ns, not at 10 and 20 ns. From an already aligned positive edge, waiting `N*period` can reach the same timestamp as waiting for N subsequent positive edges on an uninterrupted clock; it is not universally equivalent in phase, sensitivity, or delta ordering (p. 11).

### 8.3 Clock divider (p. 10) — initialization trap

```cpp
sc_clock clk("clk",sc_time(6,SC_NS));
sc_signal<bool> div; // initially false
void clk_method() { div.write(!div.read()); }
// SC_METHOD(clk_method); sensitive << clk.posedge_event();
// Add dont_initialize() to toggle ONLY on actual rising edges.
```

With `dont_initialize()`, the rising edges are 0,6,12,18,... ns and committed div values are 1,0,1,0,...; input period=6 ns, divider period=12 ns. Without it, the method also has a default initialization activation. In the usual SystemC scheduling of the default zero-start `sc_clock`, the initialization toggles div to 1 and the initial rising-edge activation toggles it back to 0 in a later delta at 0 ns. Thus there can be two updates at time zero; after all time-zero deltas div=0, then 1 at 6 ns, 0 at 12 ns. For a simple unambiguous exam trace, make the first rising edge nonzero or explicitly disable initialization. The clock's interface should be treated as a read-only clock by consumers; a clock signal cannot be written like a normal data signal by external processes.

### 8.4 SC_CTHREAD and reset (p. 12)

`SC_CTHREAD(run, clk.pos())` models a clocked thread. `wait()` waits for the next selected clock edge; `wait(n)` waits for n such edges. `reset_signal_is(rst,true)` declares active-high synchronous reset. On reset activation, execution returns to the beginning of the thread; place reset initialization before the first wait. A clocked thread normally first runs at its specified clock edge, rather than an extra ordinary initialization activation.

**Worked example 33 — counter with reset**

```cpp
sc_in<bool> clk,rst;
sc_out<sc_uint<4>> q;
void run() {
    sc_uint<4> n=0;
    q.write(n);
    wait();
    while(true) {
        q.write(++n);
        wait();
    }
}
// SC_CTHREAD(run,clk.pos()); reset_signal_is(rst,true);
```

Assume rising edges 0,10,20,30,40,50 ns; reset values stable before respective edges: 1,1,0,0,1,0.

| Edge (ns) | rst | q after update | Reason |
|---:|---:|---:|---|
| 0 | 1 | 0 | reset body |
| 10 | 1 | 0 | reset body again |
| 20 | 0 | 1 | loop increment |
| 30 | 0 | 2 | loop increment |
| 40 | 1 | 0 | restart |
| 50 | 0 | 1 | loop increment |

**Worked example 34 — wait(n):** assume no reset, a first activation at rising edge 0 ns, period 10 ns. `cout<<"A"; wait(3); cout<<"B"; wait(2); cout<<"C";` prints A at 0, B at 30, C at 50 ns. `wait(3)` counts three future edges, not three nanoseconds.

### 8.5 Integer, vector, and fixed-point types (pp. 14–16; slides display Lecture 12 footer)

| Type | Meaning |
|---|---|
| `sc_int<W>` / `sc_uint<W>` | Fixed-width signed/unsigned integers |
| `sc_bigint<W>` / `sc_biguint<W>` | Wider signed/unsigned integer arithmetic |
| `sc_bv<W>` | Two-state vector |
| `sc_lv<W>` | Four-state vector |
| `sc_logic` | Scalar 0,1,X,Z |
| `sc_fixed<WL,IWL,...>` / `sc_ufixed` | Signed / unsigned fixed point |

For integer assignments, consider destination width, signed interpretation, and truncation. Don't assume the expression itself has the same width as the destination. The lecture ranks native C++ types fastest, followed generally by simpler SystemC types, with arbitrary-precision/fixed-point types slower; this is qualitative, not a benchmark or guaranteed ratio.

**Worked example 35 — integer wrap and sign**

```cpp
sc_uint<4> u=15;
u=u+1;
sc_int<4> s=7;
s=s+1;
sc_uint<4> a=3,b=14;
sc_uint<4> narrow=a+b;
sc_uint<5> wide=a.to_uint()+b.to_uint();
cout << u << ' ' << s << ' ' << narrow << ' ' << wide << '\n';
```

Output: `0 -8 1 17`. Four unsigned bits hold 0..15; four signed bits hold -8..7. 17 in binary is 10001, truncated to 0001 in four bits.

**Worked example 36 — fixed-point representation and overflow**

The slide defines WL (total bits), IWL (integer bits including sign for signed types), quantization and overflow modes, and optional saturation-bit parameter. For the following examples, define `SC_INCLUDE_FX` before including `<systemc>` and use explicit modes to avoid guessing defaults.

```cpp
sc_fixed<8,4,SC_TRN,SC_WRAP> a=3.14;
sc_fixed<8,4,SC_TRN,SC_WRAP> b=-1.1;
sc_fixed<8,4,SC_TRN,SC_WRAP> c=8.0;
sc_fixed<8,4,SC_TRN,SC_SAT> d=8.0;
cout << a.to_double() << ' ' << b.to_double() << ' '
     << c.to_double() << ' ' << d.to_double() << '\n';
```

Fractional bits=4, step=1/16=0.0625, signed range -8 to 7.9375. `SC_TRN` truncates toward negative infinity; `SC_WRAP` wraps in the destination width; `SC_SAT` saturates to the representable limit. Expected mathematical values: `3.125 -1.125 -8 7.9375` (stream formatting may round the last value if precision is changed). Unsigned 8/4 would represent 0 through 15.9375. These calculations extend the slide's type syntax into exam-style examples.

---

## 9. Written practice exam — solve before reading the answers

These original exercises combine lecture concepts. For each question, write the output, the timestamp, and the reason. Where relevant, show delta cycles and pending values. No multiple-choice or true/false questions are included.

### Q1. Signal update and local variables (L2, L6)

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

### Q2. Event timing and missed notifications (L3)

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
    wait(e); cout << "A " << sc_time_stamp() << '\n';
    wait(2,SC_NS);
    wait(e); cout << "B " << sc_time_stamp() << '\n';
}
```

What is printed? What is the receiver's final state?

### Q3. Delta notification and scheduling (L3)

```cpp
sc_event e;
void A() { e.notify(SC_ZERO_TIME); cout << "A\n"; }
void B() { wait(e); cout << "B\n"; }
void C() { wait(2,SC_NS); cout << "C\n"; }
```

Give the output and times. Explain why notification order is independent of the initial thread order in this example. What changes if the notification is immediate?

### Q4. Method invocation and dynamic sensitivity (L4)

```cpp
int total=0;
void m() { // SC_METHOD, sensitive << e; no dont_initialize()
    int x=0;
    cout << ++x << ':' << ++total << '\n';
    if(total==1) next_trigger(4,SC_NS);
}
void stim() {
    wait(1,SC_NS); e.notify();
    wait(5,SC_NS); e.notify();
}
```

Give each output and its time. What happens to the 1 ns notification?

### Q5. Traffic-light protocol repair (L4)

Using the lecture's traffic-light code, trace the input sequence `F,R,R`. Identify printed times and both threads' final wait conditions. Rewrite the RED branch so a redundant R does not deadlock. Either ignore redundant R or explicitly complete an off/on cycle.

### Q6. Event queue (L4)

At 0 ns, a producer executes the following without yielding; an initialized observer prints each occurrence of `q.default_event()` and immediately waits again.

```cpp
sc_event_queue q;
q.notify(6,SC_NS); q.notify(2,SC_NS);
q.cancel_all();
q.notify(3,SC_NS); q.notify(1,SC_NS);
q.notify(1,SC_NS); q.notify(SC_ZERO_TIME);
```

List observer timestamps in order. Repeat the question replacing the queue with one `sc_event` and replacing `cancel_all()` with `cancel()` and the observer's event with that event.

### Q7. FIFO and delta cycles (L6)

```cpp
// Initially empty FIFO depth 2, single thread
int x=-1;
f.write(4); f.write(9);
bool ok=f.nb_read(x);
cout << ok << ' ' << x << '\n';
wait(SC_ZERO_TIME);
int a=f.read(); int b=f.read();
cout << a << ' ' << b << '\n';
cout << f.num_free() << '\n';
wait(SC_ZERO_TIME);
cout << f.num_free() << '\n';
```

Give all output values. Explain the difference between consuming an entry and the visibility of a freed slot.

### Q8. Mutex with three requesters (L6)

A acquires a mutex at 0 ns and holds it until 6 ns. B requests it at 2 ns with a blocking lock and holds it for 4 ns after acquisition. C tries `trylock()` at 3 ns, prints the return code, and exits if unsuccessful. Give all acquisition/release timestamps and C's output. Explain whether C's failure adds simulated time.

### Q9. Semaphore synchronization (L6)

```cpp
sc_semaphore s(0);
void A() { s.post(); s.post(); wait(5,SC_NS); s.post(); }
void B() {
    wait(1,SC_NS);
    for(int i=0;i<3;i++) {
        s.wait(); cout << i << " @ " << sc_time_stamp() << '\n';
    }
}
```

Give printed timestamps and final semaphore value. Explain why the first two notifications are not lost even though B is not waiting at 0 ns.

### Q10. Port binding and export (L7)

```cpp
// Producer has sc_port<sc_fifo_out_if<int>> p;
// Filter has sc_port<sc_fifo_in_if<int>> i;
// Filter has sc_port<sc_fifo_out_if<int>> o;
// Sink has sc_port<sc_fifo_in_if<int>> i;
// Parent constructor:
prod.p(f1); filt.i(f1); filt.o(f2); sink.i(f2);
```

Draw the modules, FIFO channels and arrows. Producer writes 3 then 5 to a depth-2 FIFO; Filter reads twice, multiplying each value by 2 and writing to another depth-2 FIFO; Sink reads twice and prints. Assume no explicit timing delays. Predict the output and times. How could f2 be made an internal channel in Filter, exposed only for external reads?

### Q11. Arbitration trace (L8)

Use round-robin with pointer initially 2, four masters numbered 0–3, and one grant per slot. Advance pointer only after a successful grant. Requests across five slots are `{0,2,3}`, `{0,3}`, `{0,1}`, `{}`, `{1,2}`. Give each grant and pointer after each slot. For the same requests, give fixed priority grants with master 0 highest.

### Q12. Bus pipeline and crossbar (L8)

Assume 5 ns cycles, six transfers, one address phase plus one data phase per transfer, no overhead or stalls. Calculate total time for pipelined and nonpipelined transfers, first-transfer latency, and steady-state throughput. For three masters accessing three distinct slaves simultaneously, explain how a fully connected crossbar could change the schedule compared with a single shared bus.

### Q13. Dynamic processes and reference binding (L9)

```cpp
void worker(int n, int& x) {
    wait(n,SC_NS); x+=n;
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

Give the output and times. What would the parent's final x be if each worker instead took its second parameter by value and used a copied `x` (no `sc_ref`)?

### Q14. Dynamic-process termination (L9)

```cpp
void child() { cout << "child\n"; }
void parent() {
    auto h=sc_spawn(sc_bind(&child));
    wait(1,SC_NS);
    wait(h.terminated_event());
    cout << "parent\n";
}
```

Trace the output and explain why the parent cannot continue. Repair the code using the process handle.

### Q15. Clock and SC_CTHREAD (L10)

A clock has period 12 ns, duty cycle 25%, first rising edge at 3 ns. Draw the first three cycles. A clocked thread begins at the first positive edge and prints `A`, executes `wait(2)`, prints `B`, executes `wait()`, and prints `C`. Assume no reset. Give the three print times. A separate method sensitive to positive edges has `dont_initialize()` and toggles a signal initialized to false; give its first four committed values.

### Q16. Integer and fixed-point trace (L2, L10)

```cpp
sc_uint<3> u=6; u=u+3;
sc_int<4> s=-8; s=s-1;
sc_fixed<6,3,SC_TRN,SC_SAT> f=4.2;
sc_fixed<6,3,SC_TRN,SC_WRAP> g=4.2;
```

Calculate u, s, f, g. State the fixed-point step size and signed representable range. Show the overflow reasoning.

### Q17. Integrated scheduling (L3, L4, L6)

```cpp
sc_signal<int> s; // initially 0
sc_event e;
void A() {
    s.write(1); e.notify(SC_ZERO_TIME);
    wait(3,SC_NS);
    s.write(2); e.notify();
}
void B() {
    wait(e); cout << "B1=" << s.read() << '\n';
    wait(e); cout << "B2=" << s.read() << '\n';
    wait(SC_ZERO_TIME); cout << "B3=" << s.read() << '\n';
}
```

Predict B's three outputs and their timestamps. Why are the first and second event deliveries different?

---

## 10. Practice exam — answer key

### A1

`5 0`, `2`, `9`, all at 0 ns. First write captures x=2; changing x does not modify the pending value. After the first update s=2. Both subsequent reads see current=2, so the pending writes are 5 then 9; after the second update s=9.

### A2

Only `A 4 ns`. Earliest pending time is 4 ns; the later 6 ns call cannot replace it. After A prints, receiver waits until 6 ns. It misses the immediate event at 5 ns, then waits indefinitely for e. With no further timed work the simulation can become quiescent.

### A3

A at 0 ns, B at 0 ns in a later delta, C at 2 ns. Both initialized threads run before the delta notification. Immediate notification produces A then B then C if B is initially waiting; otherwise B misses the event and only A and C print.

### A4

`1:1` at 0 ns, `1:2` at 4 ns, `1:3` at 6 ns. Dynamic sensitivity masks static sensitivity until the next invocation. No `next_trigger()` call during the second invocation means subsequent activation uses static sensitivity again. The 1 ns event is not replayed.

### A5

F at startup produces no output because did_red is false. First R prints on at 3 ms. Second R wakes the red process on sigs_off, but red_on is lost; off prints at 13 ms. Controller waits red_is_on, red process waits red_on. Repair by ignoring redundant R:

```cpp
case 'R':
    if (did_red) break;
    sigs_off.notify(); red_on.notify();
    wait(red_is_on); did_red=true; break;
```

To deliberately restart the red light, instead send off and wait for red_is_off before sending red_on when did_red is true. Do not send both immediate events without waiting for the off completion.

### A6

Queue: 0, 1, 1, 3 ns, with the two 1 ns occurrences separated by a delta. Single event: only 0 ns; the zero-time notification replaces the pending 1 ns notification (which had already replaced 3 ns).

### A7

```text
0 -1
4 9
0
2
```

All at time zero. The writes consume free slots immediately for additional writes, but their data is not readable until channel update. Reads consume available entries, but the newly freed slots become available to writers at the following update.

### A8

A acquires 0 ns, releases 6 ns. B blocks at 2 ns, acquires 6 ns, releases 10 ns. C prints -1 at 3 ns and exits. A failed trylock does not suspend or advance time. C never owns the mutex.

### A9

```text
0 @ 1 ns
1 @ 1 ns
2 @ 5 ns
```

Count is 2 at 0 ns, then 1 and 0 during B's first two acquisitions at 1 ns. B blocks on the third wait. A posts at 5 ns, B takes the new token, and the final count is 0. A semaphore stores the number of unconsumed tokens, unlike an event.

### A10

```text
Producer --p--> [f1] --i--> Filter --o--> [f2] --i--> Sink
```

Sink prints 6 then 10, both at 0 ns after the appropriate FIFO updates. To internalize f2, declare `sc_fifo<int> f2` in Filter and `sc_export<sc_fifo_in_if<int>> xp`. Bind `xp(f2)` inside Filter, write directly to f2 from the filter thread, and bind `sink.i(filt.xp)` in the parent. Remove the external f2 and the filter output port if no longer needed. Preserve the output order and data flow.

### A11

| Slot | Round-robin grant | Next pointer | Fixed grant |
|---|---|---|---|
| 0 | 2 | 3 | 0 |
| 1 | 3 | 0 | 0 |
| 2 | 0 | 1 | 0 |
| 3 | none | 1 | none |
| 4 | 1 | 2 | 1 |

### A12

Nonpipelined 12 cycles = 60 ns; pipelined 7 cycles = 35 ns. First transfer latency is 10 ns in both models. Steady-state pipeline throughput is one transfer every 5 ns (200 million transfers/s), versus one every 10 ns without overlap. Independent crossbar routes allow concurrent accesses to distinct slaves; the shared bus must serialize use of its common resource. Actual speedup depends on slave timing and available routes.

### A13

`12 @ 2 ns`, `17 @ 5 ns`, `final 17` at 5 ns. Both workers update the same original integer. With by-value workers, the children each start from a copy of 10, print 12 and 15 respectively, and the parent prints `final 10` at 5 ns.

### A14

Child prints at 0 ns, terminates, and its termination notification has already passed by the time the parent calls wait at 1 ns. Parent never prints. Repair:

```cpp
if (!h.terminated()) wait(h.terminated_event());
cout << "parent\n";
```

The repaired parent prints at 1 ns. A join or a stored completion state is preferable to relying on an event that may already have occurred.

### A15

Rising edges 3,15,27,39 ns; falling edges 6,18,30,42 ns. A=3 ns, B=27 ns, C=39 ns. Method toggles to 1 at 3 ns, 0 at 15 ns, 1 at 27 ns, 0 at 39 ns (after update). Do not count the edge at which the thread has already begun as one of the future edges in `wait(2)`.

### A16

u=1 (9 mod 8), s=7 (-9 wraps to 7 in four-bit two's complement). Fixed-point fractional bits=3, step=0.125, signed range -4 to 3.875. 4.2 truncates to 4.125; saturation gives f=3.875, wrap subtracts 8 giving g=-3.875.

### A17

```text
B1=1   // 0 ns, later delta
B2=1   // 3 ns, same evaluation phase as A's write
B3=2   // 3 ns, next delta
```

Delta notification occurs after signal update, so B1 sees the new value. Immediate notification wakes B during evaluation, before the update of s=2; B2 reads the old value. B's zero-time wait crosses the update boundary, so B3 sees 2. This is a common exam pattern: notification style and signal visibility are related but not identical.

---

## 11. Final exam quick reference — use during a trace

| If you see... | Write down / do this |
|---|---|
| `SC_THREAD` | Current instruction; locals retained across waits |
| `SC_METHOD` | Restart from top; ordinary locals recreated |
| `dont_initialize()` | No default initialization execution |
| `wait(t)` | Wake at current time + t |
| `wait(SC_ZERO_TIME)` | Next delta, same timestamp |
| `wait()` | Static sensitivity, or selected edge for clocked thread |
| `next_trigger(...)` | Next method trigger; last call overrides previous calls |
| `notify()` | Mark waiting processes runnable, do not preempt sender |
| `notify(SC_ZERO_TIME)` | Deliver after current evaluation/update |
| `notify(t)` | Keep earliest pending notification for one sc_event |
| `sc_event_queue` | Track all queued occurrences, even same time |
| `sc_signal.write(x)` | Set pending value; commit after evaluation |
| `sc_fifo.write/read` | Check capacity/data visibility, possibly block until update |
| `trylock/trywait` | 0 success, -1 failure, no blocking |
| `nb_read/nb_write` | Boolean success; failure does not suspend |
| `sc_port<IF>` | Look at IF and actual call to determine data direction |
| `sc_export<IF>` | Expose a channel/interface to another module |
| `sc_spawn` | New process, parent continues until it yields |
| `sc_ref` | Original variable, not a copy |
| `SC_JOIN` | Continue after all children terminate |
| `sc_clock` | Compute edges from period, duty cycle, start, polarity |
| `wait(n)` in SC_CTHREAD | Count n future selected clock edges |
| `sc_uint<W>` | Reduce to W bits on assignment |
| `sc_int<W>` | Interpret W-bit two's complement |
| `sc_fixed<WL,IWL>` | Fractional bits = WL−IWL; apply quantization/overflow mode |

### Source notes and limitations

All eight supplied decks were reviewed; the guide follows their subject order. Page references identify the relevant slide ranges. Numerical examples and practice problems are educational adaptations, not official exam questions. Slides with incomplete code (gas station, video mixer, some hierarchy/reporting examples) do not determine a unique full-program output; assumptions and repairs are identified where used. Some slides use older API notation or simplified definitions; those points are flagged rather than silently treated as universal rules. No compiler/simulator was used to validate the snippets; outputs are manually derived. Consult the SystemC release used in your course for version-sensitive behavior.

Source files:

- `468Lec02_SC_Start(1).pdf` — 14 pages
- `468Lec03_SC_Concurrency(1).pdf` — 18 pages
- `468Lec04_SC_Processes(4).pdf` — 12 pages
- `468Lec06_SC_Channels.pdf` — 18 pages
- `468Lec07_SC_Ports(1).pdf` — 24 pages
- `468Lec08_Bus(1).pdf` — 22 pages
- `468Lec09_SC_DynamicProcesses.pdf` — 23 pages
- `468Lec10_SC_Utilities.pdf` — 16 pages
