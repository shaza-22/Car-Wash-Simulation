# Car Wash Service Station Simulation

This project implements a multithreaded car wash and service station simulator using the classic producer-consumer pattern with a bounded buffer. Cars are modeled as producer threads, pumps are modeled as consumer threads, and semaphores coordinate access to the shared waiting area and service bays.

The simulation includes a Swing-based graphical interface that shows the waiting queue, pump status, and a live activity log as cars arrive, wait, enter service, and leave the station.

## Project Overview

The system models a service station with:

- A fixed-size waiting area for incoming cars.
- Multiple service bays that can work concurrently.
- Producer threads representing cars entering the station.
- Consumer threads representing pumps taking cars from the queue.
- A bounded buffer implemented with a queue.
- Semaphores for empty slots, filled slots, and available service bays.
- A mutex to protect shared queue and state updates.
- A GUI dashboard for queue and pump visualization.

## How It Works

1. The user enters the waiting area capacity, number of pumps, and car arrival order.
2. Car threads arrive and wait for an empty queue slot if the waiting area is full.
3. Pump threads wait until a car is available in the queue.
4. A pump removes a car from the queue, acquires a service bay, performs service, then releases the bay.
5. The GUI updates each queue slot, pump state, and activity log during the simulation.

## Files

- `ServiceStation.java` - complete Java source code for the simulator, including the GUI, semaphore, car, and pump classes.

## Requirements

- Java Development Kit 8 or newer.

## Run

Compile the source:

```bash
javac ServiceStation.java
```

Run the simulator:

```bash
java ServiceStation
```

Example input:

```text
Enter garage waiting area size (1-10): 5
Enter number of pumps/service bays (at least 1): 3
Enter cars arriving (order, comma-separated): C1,C2,C3,C4,C5
```

## Notes

The waiting area capacity is limited to values from 1 to 10. The simulator uses Java Swing, so it opens a desktop window when run.
