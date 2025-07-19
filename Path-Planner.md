For help using and installing Path Planner click [here](https://pathplanner.dev/home.html).   To assign the commands in path planner you need to go to RobotContainer.java. registerPathPlannerCommands is where you will register all commands that path planner uses to actual commands in your code. You have to make sure the commands are named exactly the same as they are in path planner. The first parameter of registerCommand is the name of the command in path planner.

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
---
Making a command for path planner is just like making a command for anything else. The big difference is the fact that you assign them to path planner commands in RobotContainer.java. You can even make a command that is for path planner and also assign it to a button during teleop. NOTE: If you make a command exclusively for path planner it is recommended that you name it as such.
```java
package frc.robot.commands;

import frc.robot.subsystems.CoralSubsystem;
import edu.wpi.first.wpilibj2.command.Command;

/**
 * Coral intake command that uses the limit switch to stop the intake when the
 * coral is loaded.
 */
public class AutoCoralOuttake extends Command {
  private final CoralSubsystem coralSubsystem;

  /**
   * Creates a new CoralIntakeCommand.
   * 
   * @param subsystem Coral subsystem
   */
  public AutoCoralOuttake(CoralSubsystem subsystem) {
    coralSubsystem = subsystem;

    addRequirements(subsystem);
  }

  @Override
  public void initialize() {
    coralSubsystem.autoStartOuttake();
  }

  @Override
  public void execute() {
  }

  /**
   * @param interrupted
   */
  // Called once the command ends or is interrupted.
  @Override
  public void end(boolean interrupted) {
    coralSubsystem.stop();
  }

  // Returns true when the command should end.
  @Override
  public boolean isFinished() {
    // return coralSubsystem.isCoralLoaded();
    return CoralSubsystem.isTimeDone();
  }
}
```