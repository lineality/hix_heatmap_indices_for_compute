# HIX Heatmap Indices for Compute (Project Outline)
*"Somebody wake up HIX."*

##### 2026.11.01-... Geoffrey Gordon Ashbrook

```
| |()\\//
| |||//\\
```
https://github.com/lineality/hix_heatmap_indices_for_compute 

#### performance-behavior analysis tools and practices for design-performance improvement

### Liebig-Barrel, Time, Memory, Behavior, Code, Compilation, Compute, Riparian Data, Physical Modeling

hix_heatmap_indices_for_compute.rs
hix.exe

Software DFM (design for manufacture - for software)



What contexts should be landscaped so as to make descriptions and evaluations of performance, and arguments for or against optimization, meaningful?



#### Preamble Notes:

- Liebig's Barrel: https://en.wikipedia.org/wiki/Liebig%27s_law_of_the_minimum 

- Holzmann: https://spinroot.com/gerard/pdf/P10.pdf 

- HIX is currently focused on the Rust-language. The overall scope is a broader topic and can be (e.g. for comparison-planning-design discussion) expanded for odin-lang, zig-lang, c, cpp, etc.



# Mapping Code Performance

Goal: A tool-set to analyze and report on code performance behavior to be able to improve code design.

Part of the context here is what might be seen as an array of ~modes, styles, and contexts, comparing and combining modes of what might be described as Development-Modes of code with (what might be described as) Implementation/Context type "modes." This is of course a cartoonish simplification of many more factors and contexts (such as hardware and stack, embedded or 'systems programming', virtualized and cloud, etc., but sometimes having a universally discussable place to start holds sufficient merit to warrant.

By visualizing this design/development/deployment/improvement/maintenance problem-space landscape, we might be able to better focus on various needs and goals and their priorities. For example, what information/data are we using to navigate and decide within this problem space? This array can be seen as a data-information-question array: Do data compellingly suggest that there is work to be done (or not) in any of these areas? What are leads to more deeply investigate? What are 'smoking guns'? Etc. What is ambiguous? What are tradeoffs, etc? 

For example, what might at first seem trivial can quickly become an endless Escher labyrinth. You might wonder why Test vs. Debug Vs. Production is phylo-taxically split? [phylogeny/taxonomy, 'lumpers and splitters'] Isn't everyone interested in production-performance? Interesting question: Strangely, virtually no-one is interested in production-performance though the novitiate insight (appraising the emperor's wardrobe) is likely spot on: performance should matter. That's one pin in the case-map. But much software is used and continually developed for 'in-house' use (R&D, internal use, POC, etc), which means it may live largely in the 'debug' and testing categories, which can have different desired priorities, and all of this may shift over time; not seeing and planning where you are and will be in this large possible array of problem spaces may lead to oversights and miscommunications.  

| Implementation-Context Mode | Test / Analysis Mode | Debug Mode | Production Release Mode |
| :--- | :--- | :--- | :--- |
| **1. Classic Single-Thread, Single-Core, Scale-less Generic-Uniform-Load Mode** | | | |
| **2. Secure & Hot Regions Mode** | | | |
| **3. Multi-Core, Multi-Thread, Scale-Dependent Mode** | | | |
| **4. Stateless Parallel Lambda-Mode** *(e.g., Erlang-style for high telecom-scale)* | | | |
| **5. GPU / TPU / NPU / {whatever}PU Parallel Mode** | | | |


#### X axis: Holzmann-Type Development-Modes

1. Test/Analysis Mode
2. Debug Mode
3. Production Release Mode


#### Y Axis: Implementation-Context Modes

1. Classic Single-Thread, Single-Core, Scale-less Generic-Uniform-Load Mode: maximizing stack pre-allocation, minimizing heap allocation, etc.
2. Secure & Hot Regions Mode: Branchless conditionals, cache management, prediction-anticipation management, loop unrolling, optimized types and calculations, inline/naked assembly language, etc. 
3. Multi-Core, Multi-Thread, Scale-Dependent Mode
4. Stateless Parallel (CPU ?) Lambda-Mode (Where scale justifies creating maybe like erlang for telecom industry)
5. _PU Parallel Mode: Cuda Kernels & PTX, AMD ROCm, etc.; unified memory systems, etc. 

(x and y are arbitrary here.)

In this context, this idea is to (baby steps from crude starting point) explore systems, focusing on Rust, to get eval/analytics numbers on such things as:


# hix_heatmap_indices_for_compute: empirical and dynamic code analysis 

The 'indices' aspect of this, beyond providing various raw-data for human interpretation, is somewhat aspirational but perhaps can be achieved by disambiguating different areas for indices where what they represent can be notably different.


#### Raw-Type Indices:
1. Count-Heat-Index Per Loop & Function
2. Time-Heat-Index Per Loop & Function
3. Some Count Heat Function(s) Per Loop & Function
4. Inner-Element-Heat within Notable Loops & Functions



### Interpretive Indices: Good vs. Bad Indices
A critical distinction between types of indices is the basic distinction between saying that a loop or function is prominent and should be vs. saying that a given region is prominent and it should not be, indicating that something should be changed. This may be similar to saying highly-represented in a neutral way, vs. something being over-represented in a pejorative way. 

There may also be ~intermediary levels of index and evaluation. (Any of these  may be in highly specific areas with specific data, measures, and tests.) e.g.

1. raw counts and times (possibly together, possibly sometimes necessarily not co-recorded).

2. Areas of interest (e.g. 'hot loop' that should be scrutinized but might already be as good as it gets).

3. Possible Warning Signs of possibly-bad measureables, but still needs manual inspection. 

4. Highly likely bad-behavior (still needs inspection, but unlikely to be ok most of the time (e.g. might be bad but least-worst and unavoidable).

5. Measurably-Bad: Definitely something is wrong.

6. Common-Issue & Known common solution-improvements (still open to inspection and decision)

7. Solutions so clear to problems so clear that the solutions can be (if not ideally) fully automated.

(These 'levels' can also be used, in some cases, to identify and organize report sections.)


### Contextual Tradeoff Priorities for Optimization

In the short term for planning-organization, in the long-term for specific functionality, a user should set down what their Contextual Tradeoff Priorities for Optimization are.

Three dimensions for planning/specifying contexts and priorities:
- 1. Policy x 
- 2. Priority-Focus x 
- 3. Code-Region-Type 

1. Policy: (exclusive)
- Neutral Policy
- Balance (or Balance with {other area([s])}, possibly proportional/tradeoff)
- Excluded / Must not use at all
- Exclusive / Must use only (Exclusively) 
- Maximized / Use as Optimal 
- Minimized / Reduce-Footprint

2. Priority-Focus Areas: (not exclusive / often combined)
- Security / Privacy
- Resilience, Redundancy, & (Edge) Case Handling
- Stack Memory
- Heap Memory
- Network-Use
- CPU Core Use
- Disk I/O Use
- GPU Use
- Scalability
- Boot-Time
- Shutdown-Time
- Speed / Action-Response-Time
- Database-ACID Time
- Cross-Platform-Ness
- Edge-Embedded-Ness
- Batch-Bulk
- Single
- uniform demand
- heterogeneous demand
- Scheduled
- Sporadic 
(e.g. scheduled large batches scaled for parallel vs. sporadic individual operations)


3. Code-Region-Type:
- Hot
- Cold
- Tepid
- Bi-polar


## "Debugger"s, Bugs, Features and Tradeoffs: Compile-Time & Run-Time "Error"/Bug Debugging vs. Performance/Design "Error" "Debugging"

From GDB to the Rad-Debugger (and from the history of terms such as 'bug' and 'breakpoint' going back to the Eniac-6 (https://www.amazon.com/Proving-Ground-Untold-Programmed-Computer/dp/B09KK1QHKM/), the topic of debugging seems to be generally neglected (as in tools for debugging and education about it) and perhaps overly ambiguous: Does, or should, the term 'debug' and 'debugger' refer to Design-Performance-Behavior analysis (e.g.) assuming that the overt 'this does not compile' and 'this does not run' issues have been found and removed? 

Is there overlap or not-overlap between, e.g. Hollzmans's discussion of "static analysis" (for compile-time & run-time "error" issues) be 

A. clearly separated / demarcated from
B. interfaced with
C. completely interdigitated with

The need for [and need for tools for] (what seems to be parallel vocabulary and tools for) static analysis (tools), performance (e.g. critical-systems) audits & transparency, memory-behavior management tools and mechanisms, and "debugging' tools for Performance/Design issues (vs. compile-time & run-time "error" issues)?

At time of writing, I have no idea. Is hix clearly a 'debugger' or clearly not a 'debugger'? 

e.g. See: Ryan Fleury & Casey Muratori on history of Debuggers:
https://www.youtube.com/watch?v=UzD_Ze6zFKA 

As I was taught by Prof. Skip Ellis, how a program/system performs is entirely material to the question of whether it is pragmatically functional in the real world; i.e. a lack of design-performance is equivalent to an error that prevents use and functioning.

Generally in the mid-late 2020s, (while many are recreationally hype-farming about "AI") there is a notable absence of design-performance and performance-behavior analysis tools or practices across all areas of systems and software development that I am aware of (which does not mean everywhere).



### ~Types of Analysis

0. Dashboard, Report-Organization: Useful presentation and exploration of data. E.g. Specific types and sub-types of head and tracing back what/where was measured how. (terminal/TUI, file(e.g. json), HTML, PDF)

1. Primary Count-Hot: execution frequency profiling (relative count-heat)

2. Secondary Time-Hot: execution time profiling (relative per-count time-heat)

3. Meta Heat, Count + Time: count alone and time alone may not surface combined-priminance.
e.g. ~ (maybe)
total_site_time ≈ site_call_count × avg_time_per_call
run_share  = total_site_time / total_time


### Performance Quadrant: 
- High count, high time/call
- High count, low time/call
- Low count, high time/call
- Low count, low time/call

4. (Optional/Theoretical) Tertiary Element-Hot: Specific Hot/Lag region analysis: what in/around/about a hot/lag function/loop is the issue? There may (or may not) be some cases where this is feasible; doubtless there are many cases where this is not feasible and unambiguous. "Heat" vs. "Friction" (not to get bogged down in bad analogies): Heat is important raw data but does not directly indicate an issue. Are there any (probably very contextual) issue-identifications that can be either possibly pointed to or clearly defined?

5. (Very Theoretical) Supplemental: Suggestions: Specific Hot/Lag region analysis: what in/around/about a hot/lag function/loop is the solution? (Interesting to think about but probably only very rarely clear.)


Primary, Secondary & Meta data are the empirical experiments to generate data and standard-report those data: the data based on which decisions are made.

Tertiary and Supplemental are the fuzzy areas for human-use of the primary-secondary results, which in most cases will be too vague to automate. There may however be some common-cases where common-recommendations/best-practice are available.

These parts may also frame out MVP steps, with some Dashboard/Report (terminal/TUI, file(e.g. json), HTML, PDF) existing at each stage.

- MVP 1.1: Primary Count
- MVP 1.2: Secondary Time
- MVP 1.3: Meta-Data Calculations
- MVP 1.4: Tertiary
- MVP 1.5: Supplemental
- MVP 1.6: Specific Implementation-Area Analysis
- MVP 1.7: Region Zoom-In Data-collection & Analysis

It is somewhat open-ended how to use the quad-report, in terms of the overall scope of making a Liebig's Barrel model of how the code runs. Are there big gaps or only small ones? How many gaps are there? Is the barrel a normal barrel with microscopic gaps, or a ravaged-skeleton with vastly different cooper-lengths? Could/should this be scored? Is this unavoidable or preventable? etc.
 
1. There is some low-hanging fruit, such as top-N for three high areas, and maybe bottom-N for low-low. 
2. There is overall meta-data about that part of the quad (e.g. how much of the time/cpu/ram is 'high high' using? 1% vs. 99%? How many of the functions/loops are in each quad? etc.
3. There may also be other uses such as boundaries/clusters. E.g. possibly, in the case of a program that is already optimized the boundary/transition/riparian-zone between each quad might be 'smooth' and gradual. Whereas a program with some extremely un-optimized parts might have larger disjunction/clustering between the loops/functions that are in one or another quad. 

Ideally this could be tailored towards 'preventable issues to be fixed' vs. 'inevitable natural differences in loop/fn heat' 

Two possible 'modes' for using this tool are:
1. Looking at heat, which might or might not be natural differences (you can't tell unless you look) (maybe the default)
2. Identifying patterns or signatures that are not just 'places to look for issues that might not exist' but that are likely issues themselves detected directly. (maybe speculative)

#### Maybe: (Can probably be divided into a larger cleaner framework)
- Level 1 Macro (MVP): Function-Loop Level Maps, Scores
- Level 2 (Zoom-in): Inside Hot Functions & Loops: Maps, Scores


# MVP Overview:

#### count, report, and analyze these metrics:

1. raw count: how often each function is called 
2. raw count: how often is each region run
3. derived: Scale thresholds: Does the scale of use justify taking a different approach (or having an alternate path, e.g. the classic CPU vs. GPU load pivot, where above a given scale GPU is cheaper, but before that it is more expensive (maybe erlang type cpu/distributed lambda-function-abstraction is similar?)


#### Report can include:
1. raw count, percent, log per "function" 
2. raw count, percent, log per 'loop'/region
3. maybe included above or separate, some indication of use-thresholds... (e.g. enough scale for more-parallel use?)

Q: What represents a hot-region to be re-designed... maybe largely a human choice? or... some thresholds?

Q: detecting regions to track other than loops (or specific loops)

- Maybe some other analysis to see if a region is worth monitoring... 

e.g. Loop vs. Function:
A function may only run once but still contain a hot-loop
but a not-loop function... will at least on a first pass be counted as spotted? So maybe only loops and functions (not other regions) to be counted?


#### Primary Analysis: 
'heat map' of functions and loop counts: Relative Heat Counts, Logs, Percents, for N-time or N-max-loops (u32)

#### Secondary Analysis: 
Lag-Map: How-Slow: a super-duper-slow function/loop might not be called that many times because it is so slow. 

#### Meta-Analysis: 
Where to improve how?
In some cases another step of digging may be needed: e.g. If a given function is hot or laggy, what exactly in/about that function is the issue/solution?


### Analysis that scales with sanity: for small or large projects
- Tiny-Slim Projects: Tunnels: https://github.com/lineality/tunnels 
- Medium-Slim Projects: Lines, FF, Uma; 
https://github.com/lineality/lines_editor, 
https://github.com/lineality/ff_file_manager_minimal_rust 
- Variable Size Projects: https://github.com/lineality/granmo_model_nlp_classifier_rust 
- Larger Projects: https://github.com/pumpkin-mc/pumpkin


## Overall Workflow:

### Scoping Sources & Targets

This is a larger heterogenous problem space with no single navigation path or context, but we can and will start somewhere.

The question of what data are being targeted and what the options are for getting those data will also be factors in approaches taken. 

For example:

1. Getting and analyzing basic count and time data make sense as a first-scope with more elaborate data and analysis being later scope.

2. The differences between 1. perf 2. Samply, also notable. While linux only, perf seems to align better with the scope of this project, while Samply seems to suffer from the 'fast fashion software curse': Easy! Everywhere! Convenience! Trendy! Don't get left behind! Believe! which are usually red flags; as I understand it Samply closely fits the very standard profile of 'Start fast, move fast, and hit brick wall fast' (and then redesign from square one without that fatal dependency flaw).

If there are notable Samply deep-features (not conveniences) then possible future scope may be optional Samply analysis. E.g. samply use of on-the-fly analysis and 'framehop' (if those are correct to mention) might be used or their concepts borrowed.

On-The-Fly-perf may be a needed partner-module that goes with HIX. On the other hand, being able to record an optional audit-record (however large) may also be useful functionality. 

3. Manual inspection (e.g. adding counting/timing monitoring to code) is probably not needed or desirable for initial overall count-time scope, though it may be useful for specific-region-zoom-in later. LLVM, linux-perf, and cargo, may provide best-matching tools that align with 'first-scan' starting features.

4. Other tools like rad-debugger features should be examined.


#### Future Features

Future functionality goals are also part of the puzzle, for example where first-features are expected to lead-bridge to those (or not). 

Trying to dig or peer in some way to some depth into the 'implimentation' areas mentioned above and explore what situations and possible improvement directions are is the overall scope-goal.

While using existing tools may make the most sense or be unavoidable, the ethos of the type of software the HIX is built with values 'roll your own' 'in-house' zero-dependency type tools. This might be unrealistic or infeasible, but long-term deeper features and maintainability usually interdigitate with native in-house implementations. E.g. one cannot very well compare the resulting binaries and memory-count-time behaviors across different OS, architectures, and compilers, and build-settings, if LLVM is built in as the hidden-magic-kludge. The initial focus here is on Rust, but the larger problem space extends across c-family, fil-c, zig, odin, embedded devices, and may get into the 'Proto-Type' set of puzzles ( https://github.com/lineality/operations_memory_state_manager ). Again, naive-ambission may be impractical, and the target-scope is not (and should not be) all of the real larger problem space, but knowing what that problem-space is is still required due-dilligence. 


### Lower-Level Approaches Compared

In a context of First-Scope-Design we will consider two general approaches, of which a hybrid may (or may not) eventually be used. 
1. Using Linux, LLVM & Rust compile tools to inspect without modifying code.
2. Adding measurement-inspection code to a repo.

(In theory a manual code-insertion system could be adapted to more languages and platforms (e.g. not restricted to Rust on Linux).)


1. Living off the Land / Living with the Locals
2. DIY Surgery
3. Bughunt Radar

## Approach 1: Living off the Land / Living with the Locals

Using Linux, LLVM & Rust compile tools to inspect without modifying code.

Use a rust compiler flag: 
```shell
-C instrument-coverage
```

to count each function/loop

This should produce a .profraw file.  
Then using an LLVM tool such as llvm-cov export or cargo llvm-cov --json, 
export/convert the .profraw file into readable json.
 

(note: this may not be able to count 'regions' of a function/loop specified for deeper analysis, which may eventually be needed to analyze and compare parts of a given function/loop)

For time, run the repo using a 'profiler' such as samply or perf.

'samply' exports to a Gecko JSON format. (maybe)
Maybe easier to use (linux, macOS(bsd), windows-os

'perf' exports using either a perf script or text report. (?)
output may be less standardized.

Both ~should record data including a usable/comparable source file path, line numbers and / or "function" names.

(note by claude:
```
To keep perf manageable:

POC-2a: self time only. Sample without call graphs and attribute each sample to its leaf frame. This is a tiny parse with small files, and it cannot fail because of unwinding.
POC-2b: inclusive time. Use frame-pointer call graphs (-C force-frame-pointers=yes), never DWARF unwinding. Cap the stack depth per sample, which keeps loops bounded.
```

## Approach 2: DIY Surgery

1. Make an ephemeral copy (or copies) of a repo
2. Add code to specific (or all) functions/loops that monitor/test time/count for record analytics (this could be streamed to a server, recorded in state-memory, recorded in a file, etc.)
3. Crunch the numbers
4. Observe in real-time (optional)
5. Publish a report (optional)


### Types, Uses:

1. Simple Ping Metrics: Record each time a function/loop/region is entered. 

2. Start-Stop-Diff Metrics: Record start time at start of function/loop/region, end at end, and diff between start and end. This is likely not for use on everything in the code, but for specific monitoring. 

3. Lag-Testing: Introduce a N-milisecond pause in a given place for the tester to observe what (if any) effect there is.


### Counts/Events

A. adding a counter directly to an audit structure in memory (arguably ideal in most cases), or

B. appending to a file

C. creating a 'count' stub-file in a directory (may be async-safe) (rarely or never needed)

D. Setting up a server to receive endpoints hits


### Time Measures:
While unfashionable, it may be necessary to use the original direct simple approach of writing time-log measures into various scales of a project in order to get accurate run-time measures.

cargo llvm-cov only operates by first recompiling the code, making run-time not including compile-time sometimes difficult or impossible to obtain by one or another method.

At this early stage it is unclear if there is a simple fix or no fix.

In theory overall start-stop timestamp code could be easily and unobtrusively added, e.g. if overall code (due to included compilation time) might be one edgecase where adding inspection code is useful. 

Individual targeted region timing may also be another use-case for added inspection code.


### Approach 3. Bughunt Radar / Client-Server Realtime Tracker [JP-Over]

The idea behind the Bughunt Radar / Client-Server Realtime Tracker is (related to DIY/Maffia-Surgery in implanting your own tracking devices) an alternative to using either RAM or files or such methods to store performance data for 'later' analysis: instead this approach send 'pings' (or other data) to the equivalent of endpoints in a separate client/server (depending on who is technically in what role) in real-time, so that you can watch (e.g. count) activity in some kind of graphical or spread-sheet like display (in real-time as you use the application in add-hoc ways a separate window/terminal). This could report counts, but it could also relay 'state' values like a debugger-server. It can A. show 'current' values, or cumulative values, or value patterns over time (time-graph), etc. Kind of like a Japanese Pizza. 





### Four Time Options

Another basic design question is how high/long to count.

Naive Count Parameter A: Count up to a given time-duration
Naive Count Parameter B: Count up to the first limited reached by any counter
Naive Count Parameter C: Both A and B, whichever happens first

Or it may be that A is better, assuming that potentially large counts are fine, because it will give a more accurate measure, e.g. 5-10 minutes of program run-time over various behaviors.


Naive Count Parameter D: If duration can be arbitrary, then whenever the program is stopped. 


### MVP approach to "Observer Effect" modeling and avoidance

compare minimal and complete versions of time-measurements:
1. coarse boundaries (functions, outer tasks), vs.
2. more extensive inspection

If there is a difference, that is noted. If there isn't a difference, then that is noted.

Placing individual trackers may avoid or minimize observer-effect.


# Assumptions:
1. adding code and run-audits will slow down the application, but some useful information might still be obtained.

2. For counts, only function and loop counts are needed, not 'region' counts because (the assumption goes) region-counts are included in either function or loop counts. E.g. in terms of overall relative counts, a loop in a rarely called function will be hot, but there is no region in a cold function or cold loop that is hot.

3. semi-assumption: static-analysis will not necessarily tell you about these issues as clearly as empirical data (but some static-analysis might be useful too) ... or maybe that's wrong.

4. Functions here are assumed to be often large/long and performance (not aesthetics) oriented

5. Various existing tools are known/assumed to do some or all of various part of this scope:

- rust-code-analysis crate parses Rust source; reports each function time-span and loop constructs (FOR, WHILE, WHILES, …), with line numbers

- cargo flamegraph, flamegraph-rs, perf, samply: Lag-map

(cargo-perf?) https://docs.rs/cargo-perf/0.5.5/cargo_perf/ "Static analysis for async Rust performance anti-patterns.

cargo-perf complements clippy with checks specific to async code and common loop-related performance issues that clippy doesn’t catch."

- cargo llvm-cov / tarpaulin

- perf annotate: gives source-annotated sample counts

- cargo bench

- DHAT, heaptrack: memory lag analysis

- tokio-console: Async runtime attribution

- Criterion

- callgrind

- cargo-perf lints

- Clippy perf lints


6. A given 'region' of code may be implemented in various ways:
- recursion (banned here)
- "branched" conditional
- "branchless" conditional
- loops
- stateful
- stateless
- oop abstractions aspiring to negative-cost (but aspirations tend to be mental illness in disguise)
- raw assembler
- etc.


7. Some types/implementations of analysis do not scale well:

- AST: While I assume that some people will want to one-hammer-everything-nails turn this into an AST project, I want to look more closely at where this makes sense or not. E.g. for a small project an AST (or similar model) might help conceptually and practically. However, an initial larger-scale use-case for hix_heatmap_indices_for_compute is https://github.com/pumpkin-mc/pumpkin , where pumpkin-mc is so big that it literally crashes a better than normal computer to just open the zed editor when it runs the Rust Language Server (possibly: to build the AST) to look at a file. 

Part of the core-idea here is analysis that scales with sanity. 


8. Scale and separation of processes: It may be that a 'single' analysis is broken up into various parts and steps, such as 'prioritization' steps that eliminate the large numbers of cold functions and loops.

9. Where a time measure needs to be unaffected by the act of measuring then either a separate time-measure process step may be used or it may be an approximation or not possible, this should be clear in the data. E.g. the way that (maybe nested?) test-times may compound may make some times seem longer if they are not time-measured correctly. 

10. Async and counting:

Depending on the case for what is counted and how, in-memory counting may be the least-problematic, and it may be possible in many (not all) cases to count within async (with acceptable side-affects) using code such as this:

(use a HUGE grain of salt for the following brainstorm-code, these were suggested by Gemini)

(only to be used for multithreaded async (such as Tokyo))
```(grain of salt > from gemini-small-not-smart-model)
GLOBAL_COUNTERS[SITE_ID].fetch_add(1, std::sync::atomic::Ordering::Relaxed);
```

vs.
Thread-Local Counters 
```(grain of salt > from gemini-small-not-smart-model)

Step 1 (The Pad): Every waiter has their own personal notepad in their pocket (THREAD_COUNTERS).

Step 2 (The Mark): Every time an order is placed, the waiter scribbles a tally 
mark on their own pad ((*THREAD_COUNTERS...)[SITE_ID] += 1). 

Step 3 (The Flush): At the end of the night, all waiters hand their pads to the manager, who sums up the totals onto a master board (GLOBAL AUDIT REPORT).
How they relate directly in code:

Part 1: The Declaration (Where the private counters live)
You define the thread-local storage once at the top of your program:

```rust
thread_local! {
    // Every OS thread automatically gets its own private copy of this array
    static THREAD_COUNTERS: std::cell::UnsafeCell<[u64; MAX_SITES]> = 
        std::cell::UnsafeCell::new([0; MAX_SITES]);
}

Part 2: The Action (Injected into your functions/loops)
Whenever a loop or function runs, it runs this line to increment its thread's private slot:
```rust
unsafe {
    (*THREAD_COUNTERS.with(|c| c.get()))[SITE_ID] += 1;
}

Part 3: The Flush (The collection step)
At program exit (or when a timer fires), you run a collection function like this:
```rust
// A central scoreboard shared across the whole app
static MASTER_TOTALS: [AtomicU64; MAX_SITES] = ...;

pub fn flush_thread_counters() {
    THREAD_COUNTERS.with(|local| {
        let counts = unsafe { &*local.get() };
        for (site_id, &count) in counts.iter().enumerate() {
            if count > 0 {
                // Add this thread's subtotal into the master scoreboard
                MASTER_TOTALS[site_id].fetch_add(count, Ordering::Relaxed);
            }
        }
    });
}
```

11. await time-architecture analysis: a possibly useful (and possibly possible) analysis area is the design and behavior of what is awaiting what for how long. All else optimized, an await-system itself may not be designed correctly.

(maybe... comparing time-stamps at either end of the awaited code?)

12. There may already be tools for this, but A. first, what is this, and B. are existing tools missing or deficient in anything?)

13. Goal: Map and Spot the low hanging Fruit
As with any "optimization" (or massive-non-optimization issue analysis) the first priority is low hanging fruit and overall perspective. 

Liebig's barrel: https://en.wikipedia.org/wiki/Liebig%27s_law_of_the_minimum  

This tool is not (currently) conceived of as being for cases where everything is already so optimized that it is nearly impossible to unambiguously detect any limiting factor (the barrel already has no non-microscopic gaps). This tool is mainly (currently) for getting some overall data where main-types of big patterns can be generally mapped.



# Advanced future scope and features:
- Elaborate multi-phase/step analysis
- Elaborate scale-difference handling and analysis
- myriad async related cases and edge cases
- dwelling on '"real" timing'(usually not a goal at all) vs. 'relative test time approximation'(goal)


14. Policy: While having no third-party dependencies is ideal, there is a good chance that well-tested utilities exist (one would hope!) and can be used or cover all or or some of this sketch of scope. It may be possible to use no 3rd party rust crates (or so up to a point).


15. lcov always including compilation introduces a run-time monitoring obstacle. 

16. Simulated user replay (for exact re-testing) is a separate, advanced, optional scope (that might not be attempted); but it would be useful, if possibly application-specific.

 



# File Structure for Use

Test / run / modeling data should be saved to and accessed from a standardized and clearly named /modeling_data/ directory (which is safely git-ignored)

For specific data-sets, test-sets, runs, etc. within /modeling_data/ :

The sub-folders should (for organization) have unique names. HIX should give you a refuse & error-warning if you try to re-use an existing dir, e.g. potentially overwriting existing files.

The wizard can also help manage this for the cargo, llvm, perf etc. steps that also should mind file-paths.

"Run" & "analysis" names and numbers should assume they exist with past and future "runs" (so 'new!' 'shiny!' 'live in the moment!' are not good names) and should not reuse colliding names. Each name can tersely mention what it analyses: 

- run_001_lines_editor_cut_paste
- run_002_pumpkin_world_spawn_only
- analysis_001_starting_baseline
- analysis_004_after_fix_1


e.g.
```
run_NNN_<scenario> 
analysis_NNN_<purpose> 
```


# MVP-1 Scope:

1. For a whole project: Use perf tools to look at functions and loops, not (yet, if ever) file-changes for bespoke regions within functions and loops.
(Claude 5.5 is forever in a flame war with itself between using cargo/samply or perf... I cannot figure out why. cargo/samply maybe used later or in some other cases maybe)

2. Use/Output a parameter-specified Top-N quadrant report, e.g. overall data about each quadrant, and top-N examples of path-to-fn/loop in 3/4 quadrants.

3. For quad 4:4 (low,low) for which there is no need to give examples (though 
one or two might be academically useful in terms of looking at the bottom N lowest of the low...) the low/low portion of the quadrant could contain some overall metrics such as what portion of function / loops are in that group, maybe what portion of time is used by that group (which might be an indicator of how big the gaps are (e.g. if 99.9% of functions and loops are in low, low, that's probably a good sign... maybe). (Note: maybe there should be a high-level quad for overall data for all four regions?)

4. "You're a wizard, Heatmap!": Make a wizard_cli_module.rs, a Q&A bash-using module for (fedora) linux that can be called by main to semi-automate the overall process (including checking to see that things are installed). E.g. Q&A -> What is the path to the crate you want to test (required)? Is this default path to save the results-files ok (y/n)? [] Is this default path to save the report files ok (y/n)? [] etc. Store files in a standard modeling_data dir. (As the overall process grows, having a clear cli-wizard will be important for practical use, standardized use, and arguably repeat/audit/re-test use. Plan A: the wizard can ask to use an existing config-(probably TOML) file, or produce one that is saved as a result of the user's inputs. E.g. 1. (if existing config files) Would you like to use one of these files, select by number: [list] or (n)o (or empty enter), if new 2. What is the path to the project (Rust-crate) you are testing? 3. What is the name of this test-set? etc. 

run (sharing, etc) or make a hix_{}.toml file (or whatever format). 

There is a module that can be used/adapted for clean toml reading.

About Perf & Permissions:
- 1. Don't run perf using sudo
- 2. Don't run wizard using sudo
- 3. User manually configures "perf_event_paranoid" before running (along with the various installs and setup)
- 3. wizard can report if perf_event_paranoid has not been set, e.g. "Do this first, then it can run."
- 4. Wizard can detect full-sudo and halt: "Oh no, do not run this under sudo; instead, configure perf_event_paranoid and then after that run HIX not-using-sudo."

Wiz-Commands: User-commands are run in Bash using std::process::Command

Probably a default Q&A asking the user to indicate when processes start-stop, depending on what can be otherwise detected more precisely.

5. Time/duration of test probably should be included...

6. Choice of and use of perf over samply should be fully explained/documented.

7. No Yard Sale: All run/modeling files should be placed in / accessed from some standard dir such /modeling_data/ that is safely git-ignored

8. Ideally any data-visualization in reports does not use any 3rd party libraries, simple ascii version is highly practical (and terminal friendly).

9. Three ways to use/run HIX:
- Manual, A-la-carte: cli, step by step, a-la-carte
- Wizard: guided interactive (can be new or replay)
- Automated-Replay: uses config file(s), no Wizard (e.g. for fully automated workflows)



# MVP-N Scope (not MVP-1)
1. As more analysis and stages of analysis happen, should there be a json or other (semi) structured body of records to use as analysis proceeds?
2. (Maybe) Targeted Report: specific file, specific sub-module, specific function, specific loop, (maybe for a tree of functions (called by a parent function...)
3. (Maybe) nuanced async/atomic/concurrent/parallel analysis

Note: check line-length for tsv files to check how much data are being bulk-loaded.

Note: This sort of analysis mixed with repeatable input fuzzing might be useful for security and general stability testing.


# Far Out of Scope (currently):
1. automated fixes or actions on original code itself (suggestions are in scope)
2. replacing or reinventing existing tools / features
3. languages other than Rust
4. a 'heavy AST', type-analysis, etc.
5. extremely arcane/exotic use-cases
6. per-line analysis is not anticipated (that might go along with only within specific regions within functions/loops, which is all future scope)
7. Free ice cream and ponies for everybody, forever. (out of scope, currently)

Note: Fedora update 2026 11 10th: Perf: 'The 7.3.3 stable kernel rebase contains new features, improved hardware support, and a number of important fixes across the tree.'
https://github.com/perfwiki/main 
https://perfwiki.github.io/main/ 
https://packages.fedoraproject.org/pkgs/kernel/perf/fedora-45-updates.html 


## "Threads": terms and phrases to work into docs, naming
(just for fun; possibly in the wording of the wizard...):
- game over
- bug hunt
- ripping
- bishop
- cut the power
- mostly
- snap judgments
- "It's the only way to be sure."
- "you know the drill"
- "only need to know one thing: where they are"
- fifth wheel
- "somebody's gonna have to go out there. Take a portable terminal, go out there and patch in manually."
- "Not bad for a human."
- "Fifty-seven years"
- ~"platform becoming too unstable"
- "an ant-hive"

# Use-Case Examples:
- https://github.com/cair/TsetlinMachine : Rewriting and testing Granmo's python code in Rust, and test/evaluate for A. optimal single 'inference' B. optimal batch inference, C. optimal continual training, D. optimal full 'pre' training. 
- MER
- UMA
- CSVDB
- tunnels


# TODO:
```
Next features, in order (some probably already done) (suggested by Claude, so they are likely only approximately real)
```
| # | Feature | Basic steps |
|---|---|---|
| 3 | **POC-1.2-C: run metadata** | Add `--run-label`, `--run-duration-secs`, `--work-units` and `--work-unit-name`, and print them in provenance. When duration and work units are both given, show work units per minute. When work units are given, add an appended TSV column `count_per_work_unit`. Raise `MAX_CLI_FLAG_PAIRS` from 3 to 7; its guard test fails otherwise. |
| 4 | **POC-1.2-E: distribution shape, marked experimental** | Add a report-only section for functions and loops, with no TSV change: Gini coefficient, top-1 and top-10 share, largest empty-decade gap, largest rank-to-rank drop. |
| 6 | **Fresh scenario runs** (you) | New data in new `run_NNN_<scenario>` folders, each with its label, duration and work units written down. |
| 7 | **POC-2a: self time from `perf`** | Re-verify perf and mangled-name behavior on the fresh builds. Parse `perf script` text with std only, sum the sample periods per function, join onto the count data, and report unmatched and "high count, no own samples" functions. |
| 8 | **POC-2b: inclusive time** | Add frame-pointer call chains and inclusive time per function. |
| 9 | **Wizard** (`wizard_cli_module.rs`), right after POC-2 | Tool checks, a saved config file, and automatic run folders. |
| 10 | **POC-3: quadrant report** | Count against time-per-call, Top-N per quadrant, summary figures only for low/low. |

```

Notes:
1. Double check addition of option for --profile release-{} 

2. The term 'replay' if used, must be more clear between different things:
A. calling up a config in the wizard
B. cli 'replay' for automated (re)run, still with manual user-use of the application being tested
 


3. formatting: when users answer these
```
Scenario name (names run folders and this config, e.g. pumpkin_world_spawn): pumpkin_test_wiz_1
Analysis purpose (names the analysis folder) [count_baseline]: world_gen_
```
probably replace spaces with _ underscore and trip front-back spaces (maybe for all to lower-case too)

(or not allow answers with spaces; retry)



4. in the wizard,
```
cargo llvm-cov run --release --no-report --bin pumpkin
```

the phrase "--no-report" is potentially confusing. It is probably a cargo llvm-cov command, not related to HIX, but there should be a note about this.



issue, maybe issue with pumpkin, terminal freezes after using stop (but not if using cancel...)


see:
/home/oops/code/hix_heatmap_indices_for_compute/modeling_data/run_007_est_2/analysis_001_run_ctrl_c_exit

```
| |()\\//
| |||//\\
```
