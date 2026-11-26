# Schedulizer: CPU Scheduling & Deadlock Simulator

A desktop app (Python + PyQt5) that simulates how an operating system schedules processes. Enter processes, pick an algorithm and see the Gantt chart and per-process statistics.

## Algorithms

- First-Come, First-Served (FCFS)
- Round Robin (RR), with an adjustable time quantum
- Shortest Process Next (SPN)
- Shortest Remaining Time (SRT)
- Highest Response Ratio Next (HRRN)
- Priority scheduling, non-preemptive and preemptive
- Deadlock detection

## Output

- Gantt chart of the schedule
- Finish time, turnaround time, normalised turnaround time and waiting time for each process
- Averages across all processes

## Run it

```bash
pip install -r requirements.txt
python schedulizer.py
```

## Built with

Python 3 · PyQt5

Made for the Operating Systems course at NUST College of E&ME.
