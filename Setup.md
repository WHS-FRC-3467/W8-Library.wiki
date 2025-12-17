# Setup  
Setup process for WPILib VS Code, FRC game software, and other useful tools

> **Recommended:** Install everything **before build season** and verify it opens correctly. Restart your computer after major installs.

---

## Code Editor – WPILib VS Code

WPILib VS Code is the primary environment used to write, build, and deploy robot code.

1. Go to the official WPILib installation page:  
   👉 https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html

2. Download the WPILib installer for your operating system (Windows, macOS, or Linux).

3. Run the installer:
   - **Windows:** Run the `.exe` file
   - **macOS:** Open the `.dmg` and run the installer
   - **Linux:** Extract and run the installer script
   - Follow the extra steps listed in the documentation if you are **not using Windows**

4. When prompted, select:
   - **Install for All Users** (recommended on shared computers)
   - **Download VS Code** (unless you already know what you’re doing)

### What WPILib Installs
Per the documentation, the installation contains:

- **Visual Studio Code** – The code editor used for robot programming  
- **C++ Compiler** – Toolchains for building C++ code for the roboRIO  
- **Gradle** – Used for building and deploying Java/C++ robot code  
- **Java JDK/JRE** – Used to build Java robot code and run Java-based tools  
  - Installed alongside existing Java versions
  - Does *not* overwrite `JAVA_HOME`
- **WPILib Tools**, including:
  - SmartDashboard  
  - Shuffleboard  
  - RobotBuilder  
  - OutlineViewer  
  - PathWeaver  
  - Glass  
  - SysId  
  - Data Log Tool  
  - roboRIO Team Number Setter  
  - AdvantageScope  
  - Elastic  
  - WPIcal
- **WPILib Dependencies** – OpenCV and other required libraries  
- **VS Code Extensions** – WPILib and Java/C++/Python support  
- **Documentation** – Offline copies of WPILib docs and APIs  

### Verifying WPILib (optional)
After installation:
1. Open **WPILib VS Code**
2. Press `Ctrl + Shift + P`
3. Type **WPILib: Create a new project**
4. If the menu appears, the install worked correctly

---

### Git Setup in VS Code

Git is used for version control and collaboration.

1. Download Git:
   - https://git-scm.com/downloads

2. Install Git:
   - Use default options unless you know what you’re changing
   - On Windows, ensure **“Add Git to PATH”** is selected

3. Open **WPILib VS Code**
4. Verify Git:
   - Open the terminal (`Ctrl + \``)
   - Run:
     ```bash
     git --version
     ```
5. Configure your identity:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "youremail@example.com"
   git config --global user.email "youremail@example.com"
6. Sign into GitHub (optional but recommended):
    - Click the Accounts icon in the bottom-left
    - Sign in with GitHub

## FRC Driver Station Software (Windows only)

- The Driver Station is required to enable, disable, and control the robot.
- Installing Driver Station & roboRIO Imaging Tool
- Open the WPILib Installer
- Select Install FRC Game Tools
- Choose the correct competition year
- Install the following:
- FRC Driver Station
- roboRIO Imaging Tool
- Driver Station Notes
- Windows only (Driver Station does not run on macOS or Linux)
- Required on the driver laptop

## PathPlanner

PathPlanner is used to design autonomous paths.

1. Go to the releases page:
- **👉 https://github.com/mjansen4857/pathplanner/releases**
2. Download the correct installer:
    - Example: `PathPlanner-Windows-v2025.2.2-setup.exe`
3. Run the installer and follow prompts
4. After installation:
    Open PathPlanner
    Set the correct robot dimensions
    Verify your project links correctly to your robot code

## AdvantageScope
AdvantageScope is a powerful data visualization and log analysis tool.
1. Download from:
- 👉 https://github.com/Mechanical-Advantage/AdvantageScope/releases
2. Install the version for your OS
3. Open AdvantageScope and verify it launches successfully
4. AdvantageKit 

If we did not already add AdvantageKit to the robot project,Follow the repository instructions.

## Phoenix Tuner X
Phoenix Tuner X is used to configure and update CTRE motor controllers (Talon FX, CANcoder, etc.).
- Download from CTRE’s website:
👉 https://store.ctr-electronics.com/software/

- Install Phoenix Tuner X
- Connect to the robot via USB or Ethernet
- We use it to:
    - Update firmware
    - Configure CAN IDs
    - Tune motor controllers

## GrappleHook
The configuration tool for Grapple Robotics products such as the LaserCAN! It's used to view, tune, and keep LaserCANs up to date.

Download from the official repository:
- 👉 https://github.com/GrappleRobotics/GrappleHook/releases
- Look for Assets. The Windows version looks like: `GrappleHook_25.0.5_x64-setup.exe`