For help using and installing Path Planner click [here](https://pathplanner.dev/home.html). To assign the commands in path planner you need to go to RobotContainer.java. registerPathPlannerCommands is where you will register all commands that path planner uses to actual commands in your code. You have to make sure the commands are named exactly the same as they are in path planner.

```java
public void registerPathPlannerCommands() {

    NamedCommands.registerCommand("ElevatorResetCommand",
        new ResetElevator(m_elevatorSubsystem));

    NamedCommands.registerCommand("ElevatorL1Command",
        new AutoElevatorCommand(Constants.ElevatorConstants.kCoralLevel1, m_elevatorSubsystem));

    NamedCommands.registerCommand("ElevatorL3Command",
        new AutoElevatorCommand(Constants.ElevatorConstants.kCoralLevel3, m_elevatorSubsystem));

    NamedCommands.registerCommand("ElevatorL4Command",
        new AutoElevatorCommand(Constants.ElevatorConstants.kCoralLevel4, m_elevatorSubsystem));

    NamedCommands.registerCommand("ElevatorHPCommand",
        new AutoElevatorCommand(Constants.ElevatorConstants.kHumanPlayerStationLevel, m_elevatorSubsystem));

    NamedCommands.registerCommand("CoralOuttakeCommand",
        new AutoCoralOuttake(m_coralSubsystem));

    NamedCommands.registerCommand("CoralIntakeCommand",
        new CoralIntakeCommand(m_coralSubsystem));

    NamedCommands.registerCommand("PullGrenadePin",
        new PullGrenadePin(m_elevatorSubsystem));
  }
```
