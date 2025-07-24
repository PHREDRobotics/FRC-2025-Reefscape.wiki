Testing code and debugging tools vastly reduce the amount of time spent fixing bugs during the season. That time makes all the difference at the competition. You really don't want to be sitting there in the pit going down a shopping list of issues that need to be fixed.

There are a few approaches that we can use for testing. All of them can be useful in difference circumstances.

## 1. SmartDashboard
Boring on its own, but works great with logging (see below).

## 2. Logging
Checking the logs is great! You just need to put things into the logs. Many teams use AdvantageKit, a fairly complex logging framework, but for our use case the regular WPILIB logging works fine. You can read up more on the [WPILIB docs](https://docs.wpilib.org/en/stable/docs/software/telemetry/datalog.html), but here's the rundown:

In case you are on a new project, put this is the `Robot.java` constructor:

```java
DataLogManager.start(); // Starts the logger
DriverStation.startDataLog(DataLogManager.getLog()); // Optional, logs the driver station
```

Now, in a file with information you want to log:

```java
// Create a new log entry
DoubleLogEntry myLog;

...

DataLog log = DataLogManager.getLog();
myLog = new DoubleLogEntry(log, "arm/position");

...

myLog.append(arm.getPosition());
```

Alternatively, you can just use SmartDashboard or System.out.println(). Both of these are logged.

### Accessing the logs
Logs can be stored directly on the roborio, but the better way is to put a usb drive into the roborio, where it should automatically store the log files. You can then access the log files through the driver station.
> Be sure that the drive is formatted to FAT32, plug the drive in, then start the roborio.

## 3. Unit testing
Unit testing is great for testing code logic without the actual robot, and for **regression** testing. Regression testing makes sure code doesn't break after other code is added. I would recommend reading the [WPILIB docs](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/unit-testing.html) to get your head fully wrapped around it.

## 4. Simulation
Simulation is kind of the best of all worlds, except for the massive amount of setup required. Read more about it [here](https://github.com/PHREDRobotics/FRC-2025-Reefscape/wiki/Simulation).