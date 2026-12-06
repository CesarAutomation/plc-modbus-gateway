
# Session 06 — PLC Scan Cycle

## 1. What is the PLC Scan Cycle?

The PLC scan cycle is the repetitive process through which a PLC reads inputs, executes its program and updates outputs.

It consists of three main stages:

1. **Input Scan:** The PLC reads the physical inputs and updates its internal process image.
2. **Program Execution:** The PLC executes its control logic using the input values captured during the input scan.
3. **Output Update:** The PLC updates the outputs according to the results of the program execution.

After completing these three stages, the PLC starts a new cycle. This process runs automatically and continuously.

In a cyclic task, the next cycle starts at the configured interval, not immediately after the previous one ends. 
The time left between the end of the execution and the next start is idle time.

## 2. Why Does the Scan Cycle Matter?

The scan time is the time required to complete a scan cycle.

It matters because the PLC does not necessarily detect physical input changes immediately.

For example, if an input changes after the PLC has already read the inputs, the program will continue using the previous input value during the current execution. The new value will be detected during the next input scan.

Therefore, the PLC response depends on the scan cycle, input acquisition and output update times.

It is important to distinguish between scan time, task interval and total response time.

## 3. Task Configuration in SoMachine

In SoMachine v4.3, I inspected the Task Configuration of an empty M241 project called `plc_survey`.

I selected the main task named `MAST` and observed the following configuration:

| Parameter | Observed value |
|---|---|
| Task name | MAST |
| Priority | 15 |
| Type | Cyclic |
| Interval | 20 ms |
| Watchdog | Enabled |
| Watchdog time | 100 ms |
| Sensitivity | 1 |

A task defines when a program is executed.

The main task was configured as **Cyclic**, meaning that it is scheduled periodically.

The 20 ms interval represents its configured execution period, equivalent to a nominal frequency of 50 Hz.

The priority determines the execution preference of a task when multiple tasks compete for processor time. On this controller, priority 0 is the highest and priority 31 is the lowest.

The `Add call` section allows programs (POUs) to be assigned to the task for execution.

## 4. Watchdog

The watchdog is a supervision mechanism that detects excessive task execution times.

In my project, the watchdog was enabled with a time of 100 ms and a sensitivity of 1.

The watchdog time is a supervision threshold, not the normal execution time or the task interval.

The sensitivity determines the watchdog violation tolerance. With sensitivity set to 1, a single expiration is sufficient to trigger the watchdog error.

A watchdog violation can cause the controller to enter an error or HALT state.

## 5. Practical Observation

I used the SoMachine v4.3 simulator with an empty M241 project named `plc_survey`.

I located the `Task Configuration` node in the application tree and opened the `MAST` task configuration.

I observed its cyclic execution type, 20 ms interval, priority 15 and enabled watchdog configuration.

No Ladder or Structured Text logic was programmed, and no physical controller was used.

## 6. Conclusion

The PLC scan cycle is the fundamental execution mechanism of a conventional cyclic control program.

Understanding the relationship between input acquisition, program execution, output updates and task scheduling is essential for understanding PLC behavior and response times.

The task configuration determines how and when programs are scheduled, while the watchdog provides supervision against excessive execution times.
