# Basic understanding
We use simulation to test robot features without having to use the actual robot. Currently, the only simulation we have is for the swerve subsystem. It uses a library called [maple sim](https://shenzhen-robotics-alliance.github.io/maple-sim/) to do all the difficult simulation things, and we just call the right stuff.

# Abstraction
Code abstraction in FRC is mainly used in simulation. It lets you seamlessly move between real hardware and simulation in your code.

## Interfaces
The most important concept in abstraction is a java `interface`. This is a type of class that other classes can make their own implementations of, so you can switch between different implementations of a single class without having to do a thousand 'if' checks in your code every single time you want to use that class.

I used an `interface` in the simulation for the gyro. We need a real gyro when the robot is running, but a simulation gyro when the robot isn't running. If you make two classes for this, it can turn into a problem in `RobotContainer.java` when you need to specify the gyro type, but you can't easily switch between the sim class and real class. The solution to this is an `interface`. Here's the setup:

```
GyroIO.java
AHRSGyroIO.java
SimGyroIO.java
```

The `GyroIO.java` interface holds the methods that `AHRSGyroIO.java` and `SimGyroIO.java` will implement. That looks like this:

```java
package frc.robot.subsystems.swerve;

import edu.wpi.first.math.geometry.Rotation2d;

/**
 * Interface for switching between a real gyro and a simulated gyro.
 */
public interface GyroIO {
  public Rotation2d getRotation2d();

  public double getRate();

  public void reset();
}
```

All the `GyroIO.java` interface does is define the functions that the outside world will be able to access.

The `AHRSGyroIO.java` class implements the `GyroIO.java` class:

```java
package frc.robot.subsystems.swerve;

import com.studica.frc.AHRS;
import com.studica.frc.AHRS.NavXComType;

import edu.wpi.first.math.geometry.Rotation2d;

/**
 * Implements the NavX side of the GyroIO interface
 */
public class AHRSGyroIO implements GyroIO {
  private final AHRS m_gyro;

  /**
   * Creates a new AHRSGyroIO.
   * 
   * @param comType The communication type for the NavX
   */
  public AHRSGyroIO(NavXComType comType) {
    m_gyro = new AHRS(comType);
  }

  /**
   * @return Rotation2d
   */
  @Override
  public Rotation2d getRotation2d() {
    return m_gyro.getRotation2d();
  }

  @Override
  public double getRate() {
    return m_gyro.getRate();
  }

  @Override
  public void reset() {
    m_gyro.reset();
  }

}
```
The implementing classes simply override the functions defined in `GyroIO.java` with their implementation.

## Factories
Factories sound more complicated than they actually are. All they do is decide which interface implementation to give you. Here's an example of a factory for a gyro:

```java
package frc.robot.abstraction.factories;

import com.studica.frc.AHRS.NavXComType;

import frc.robot.Robot;
import frc.robot.abstraction.interfaces.GyroIO;
import frc.robot.abstraction.real.AHRSGyroIO;
import frc.robot.abstraction.sim.SimGyroIO;

public class GyroFactory {
  public static GyroIO create(NavXComType comType) {
    if (Robot.isReal())
      return new AHRSGyroIO(comType);
    else
      return new SimGyroIO();
  }
}
```

Yeah, that's it. It just checks if the robot is real or not, then returns an implementation based on that.

Also, look at that fancy if statement syntax!