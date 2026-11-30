# Advanced Parking Lot (OOD & Patterns)

This week, we are taking a major leap forward into Object-Oriented Design (OOD) and Domain-Driven Design (DDD). You will be revisiting your codebase from Assignment 3.

In the real world, requirements change constantly. What if the parking lot management wants to change how vehicles are assigned to spots — optimizing for space utilization on a busy day, but minimizing walking distance on a quiet one? In this assignment, you will refactor your existing system to adhere to SOLID principles and utilize the Strategy Pattern to make your spot-allocation logic robust and adaptable.

## Input assumptions

You may assume that all inputs satisfy the types, ranges, and preconditions
described in Assignments 3 and 4. You do not need to add validation or exception
handling for invalid inputs unless explicitly required. In particular:

- Object and collection arguments are non-null, and collections contain no null elements.
- License plates are nonempty, nonblank strings, and a vehicle is not parked again while it is already parked.
- Parking durations are nonnegative, and vehicle sizes and spot capacities are valid.
- Floor numbers and parking spot IDs are unique within a parking lot; duplicate floors or spots are not added.

## Part 1: Layered Architecture (DDD)

Currently, your `ParkingLot` class likely handles both the business logic of parking cars and the formatting of output to the console. This violates the Single Responsibility Principle.

Your first task is to separate your code into distinct layers:

* **Domain Layer:** This layer should contain all the business rules (your `Vehicle`, `ParkingSpot`, and `ParkingLot` logic). It must be entirely decoupled from how data is displayed. Your `ParkingLot` must expose a `getRecords()` method that returns the current parking records so that the console output layer can consume them.
* **Console Output Layer (`ParkingLotDisplay`):** You must move all display functionality into a dedicated class called `ParkingLotDisplay`. The `displayParkingRecords()` method should no longer live inside your core domain model. Instead, `ParkingLotDisplay` should accept the records from the domain layer and handle all formatting and printing to standard output. The output format must be **one record per line**, formatted as `<spotId> : <licensePlate>`, in insertion order (earliest parked first), with **no leading or trailing blank lines** and no blank lines between records (even after a vehicle in the middle of the order is unparked).

## Part 2: State Management & Design Autonomy

You might notice that we have not provided a strict blueprint for how to link a parked `Vehicle` to its `ParkingSpot`. To support the layered architecture from Part 1, your domain layer must expose parking records via the following interface, which the console output layer will consume:

```java
public interface ParkingRecord {
    Vehicle getVehicle();
    ParkingSpot getSpot();
}
```

You must design and implement your own concrete class that conforms to this interface to track active parked vehicles. The naming and internal structure of your concrete record class are entirely up to you.

Your `ParkingLot` must expose a `getRecords()` method with the signature:

```java
public Collection<ParkingRecord> getRecords()
```

returning the active records in the exact order they were created. The `ParkingLotDisplay.displayParkingRecords(Collection<ParkingRecord> records)` method consumes them via the `ParkingRecord` interface methods.

## Part 3: The Strategy Pattern

To make our parking lot flexible, we will implement the **Strategy Pattern** for spot allocation — the one piece of behavior most likely to change. This allows us to swap out the spot-assignment algorithm dynamically without modifying the core `ParkingLot` class.

To ensure compatibility with our automated grading tests, you **must** use the exact interface name and method signature defined below. However, the internal logic of how your concrete classes implement this method is entirely up to you.

### `ParkingStrategy`

This interface encapsulates the algorithm used to assign a specific spot to a vehicle.

```java
import java.util.Collection;

public interface ParkingStrategy {
    /**
     * Finds an appropriate, unoccupied ParkingSpot for the given vehicle.
     * Returns null if no suitable spot is found.
     */
    ParkingSpot findSpot(Vehicle vehicle, Collection<ParkingFloor> floors);
}

```

* **Required Implementation 1 — `SmallestFitParkingStrategy`:** Choose the unoccupied spot with the smallest capacity that fits the vehicle across the **entire parking lot**. Break ties by the lowest floor number, then the lowest spot ID. A smaller fitting spot on a higher floor takes priority over a larger fitting spot on a lower floor.
* **Required Implementation 2 — `ClosestToEntranceParkingStrategy`:** A new algorithm that finds the *closest available spot* to the entrance. "Closest" is defined as the spot with the lowest floor number first, then the lowest Spot ID on that floor. Unlike the first strategy, this algorithm picks the **first fitting spot** regardless of whether a smaller spot exists further away.

## Part 4: System Integration

Add a new constructor to your `ParkingLot` class that accepts the parking strategy as a parameter:

```java
public ParkingLot(ParkingStrategy parkingStrategy)
```

Keep the default no-argument constructor from Assignment 3, which should use the original Assignment 3 behavior (`SmallestFitParkingStrategy`) as the default strategy. Your `parkVehicle` method must now delegate spot selection entirely to the injected `ParkingStrategy` rather than hardcoded allocation rules.

Fee and timing logic is **unchanged** from Assignment 3: the `HOURLY_RATE` constant stays as a `public static final` constant in `ParkingLot`, and `unparkVehicle` keeps the original fee calculation (0–15 minutes free; 16+ minutes rounds up to the nearest full hour, multiplied by `HOURLY_RATE`). Only spot allocation becomes a strategy.

The `-1` return behavior of `unparkVehicle` when no vehicle with the given license plate is found (as defined in Assignment 3) must be preserved.

Spot occupancy is tracked on the `ParkingSpot` itself: when a vehicle is parked, the chosen spot must have `setOccupied(true)` called on it; when a vehicle is unparked, the spot must have `setOccupied(false)` called. This ensures `ParkingSpot.isOccupied()` is the authoritative source of truth for whether a spot is currently free.

The strategy's `findSpot()` method only selects and returns an existing spot from
the supplied floors (or `null` if none fits). It must not change spot occupancy,
parking records, or the supplied collections. `ParkingLot` is responsible for
updating occupancy and creating or removing parking records when vehicles are
parked or unparked.

## UML diagram

Update your Assignment 3 class diagram to match your final Assignment 4 design.
Show the classes and interfaces, key fields and methods, inheritance and interface
implementation, and associations with multiplicities. Include the strategies,
`ParkingLotDisplay`, and your concrete `ParkingRecord` implementation.
Export the diagram as **`Assignment4-UML.pdf`**.

## Submission

Submit a single **`Assignment4.zip`** file containing **`Assignment4-UML.pdf`**
at the top level and a top-level `src` directory with:

- `Vehicle.java`, `Bike.java`, `Car.java`, and `Truck.java`.
- `ParkingSpot.java`, `ParkingFloor.java`, and your updated `ParkingLot.java`.
- `ParkingRecord.java` and your concrete implementation of that interface.
- `ParkingLotDisplay.java`.
- `ParkingStrategy.java`, `SmallestFitParkingStrategy.java`, and `ClosestToEntranceParkingStrategy.java`.
- The provided `Main.java`, unchanged (without local practice checks).
- Any helper classes required by your implementation.

Reuse and adapt your completed Assignment 3 classes as needed; do not submit
unimplemented starter stubs. Preserve the public signatures required by this
assignment.

The ZIP should have this structure:

```text
Assignment4.zip
├── Assignment4-UML.pdf
└── src/
    ├── Vehicle.java
    ├── Bike.java
    ├── Car.java
    ├── Truck.java
    ├── ParkingSpot.java
    ├── ParkingFloor.java
    ├── ParkingLot.java
    ├── ParkingRecord.java
    ├── YourParkingRecord.java
    ├── ParkingLotDisplay.java
    ├── ParkingStrategy.java
    ├── SmallestFitParkingStrategy.java
    ├── ClosestToEntranceParkingStrategy.java
    ├── Main.java
    └── ... additional helper classes
```

`YourParkingRecord.java` is an example filename for your concrete implementation;
you may choose its name as explained in Part 2.

Do not include local practice checks, compiled `.class` files, tests, libraries,
IDE settings, or the entire project directory.

Before submitting, restore the provided `Main.java`, remove any practice-only
helper classes from `src/`, and run the following commands from the project folder
using JDK 27 and Apache Ant:

```bash
ant clean
ant check-all
ant compile
```

Ensure that your code compiles and Checkstyle reports no errors.

Submit through the Submit system and verify that you receive a confirmation
email stating that your submission passed the automated tests.
