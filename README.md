# Parking Lot Notifications (Observer Pattern)

This assignment continues the parking-lot system you built in Assignments 3 and 4. Your `ParkingLot` already manages floors, spots, and vehicles, and selects spots through a pluggable `ParkingStrategy`. Now we will make it **reactive**.

In a real parking facility, many independent components care about what happens inside the lot: a digital sign at the entrance shows how many spots are free, an audit system logs every entry and exit, and an alert system warns staff when the lot fills up. We do **not** want `ParkingLot` to know about every one of these components — that would couple our clean domain model to displays, loggers, and alarms, and we'd have to edit `ParkingLot` every time a new consumer appears.

The **Observer Pattern** solves exactly this. `ParkingLot` becomes the **Subject**: it knows only that *some* listeners want to be notified, and it broadcasts events as they happen. Each interested component implements a common listener interface and **subscribes**. Neither side depends on the other's concrete type.

## Getting Started
### Requirements
- **Java 27** (JDK). Check with `java --version`. 
- **Apache Ant**. Check with `ant -version`. 

### Get the code
```bash
git clone -b assignment5 https://github.com/RonieKrasniker/OOP-Assignments.git
cd OOP-Assignments
```
`-b assignment5` checks out this assignment's branch.

### What you may change
- Write all your code in the `src/` folder.
- **Do not change anything outside `src/`.** This includes `build.xml`, the `checkstyle/`, `lib/` and `test/` folders.


## Part 1: The Listener Interface

Define an interface `ParkingLotListener` with the following callbacks. You **must** use these exact names and signatures so the automated tests can register their own listener and verify your events:

```java
public interface ParkingLotListener {
    /** Called after a vehicle is successfully parked. */
    void onVehicleParked(ParkingRecord record);

    /** Called after a vehicle is successfully unparked. `fee` is the value returned by unparkVehicle. */
    void onVehicleUnparked(ParkingRecord record, int fee);

    /** Called at the moment the lot becomes completely full (its last free spot is taken). */
    void onLotFull();

    /** Called at the moment the lot stops being full (a spot frees up while the lot was full). */
    void onSpotAvailable();
}
```

`ParkingRecord` is the interface you defined in Assignment 4 (`getVehicle()`, `getSpot()`).

## Part 2: Making `ParkingLot` a Subject

Add subscription management to your `ParkingLot`:

```java
public void addListener(ParkingLotListener listener)
public void removeListener(ParkingLotListener listener)
```

* Listeners are notified in the order they were added.
* It must be safe to register multiple listeners, and to add or remove listeners between operations.

Now wire your existing `parkVehicle` and `unparkVehicle` methods to broadcast events. The `onLotFull` / `onSpotAvailable` events are **edge-triggered** — they fire only on the transition, not on every operation:

* **On a successful `parkVehicle`:**
  1. Fire `onVehicleParked(record)` with the record that was just created.
  2. If that park took the lot's **last** free spot (the lot now has zero free spots, and had at least one immediately before), fire `onLotFull()`.
* **On a failed `parkVehicle`** (no fitting spot, returns `false`): fire **nothing**.
* **On a successful `unparkVehicle`** (a matching vehicle was found):
  1. Fire `onVehicleUnparked(record, fee)` with the removed record and the calculated fee.
  2. If the lot was **full** (zero free spots) immediately before this unpark and now has a free spot, fire `onSpotAvailable()`.
* **On a failed `unparkVehicle`** (license plate not found, returns `-1`): fire **nothing**.

"Free spots" is derived from the authoritative `ParkingSpot.isOccupied()` state across all floors. A lot with no spots at all is never considered "full" (a `parkVehicle` on it simply fails).

**Order of operations matters:** update the lot's state (occupy/free the spot, add/remove the record) **before** you fire the corresponding event, so that a listener that queries the lot from inside its callback sees consistent state.

## Part 3: Concrete Listeners

Implement **at least two** concrete classes that implement `ParkingLotListener`. The exact names and internals are up to you, but they must be genuinely different consumers of the events. For example:

* **An availability sign** — keeps a running count of free spots; prints the current availability on every park/unpark, prints something like `LOT FULL` on `onLotFull()`, and `SPOTS AVAILABLE` on `onSpotAvailable()`.
* **An audit log** — appends a human-readable line for every park and unpark event (license plate, spot ID, and — for unparks — the fee), either to standard output or to an in-memory list it exposes.

A listener must react to events **only** through the interface callbacks; it must not reach into `ParkingLot`'s internals.

## Part 4: Demonstration & What to Submit

Write a `Main` that:

1. Builds a small lot (a couple of floors with a few spots) using your Assignment 4 `ParkingLot`.
2. Registers at least two of your concrete listeners.
3. Parks vehicles until the lot fills up (demonstrating `onVehicleParked` and a single `onLotFull`), then unparks one (demonstrating `onVehicleUnparked` with a fee and a single `onSpotAvailable`).

Submit:

* All `.java` files: the `ParkingLotListener` interface, your updated `ParkingLot`, your concrete listeners, and the supporting classes carried over from Assignments 3–4.
* Your implementation is graded by an automated test suite that registers its **own** `ParkingLotListener` and asserts which callbacks fire — and with what arguments — for a scripted sequence of park/unpark calls. The **timing and arguments of your events** are the contract, not any specific console output.
