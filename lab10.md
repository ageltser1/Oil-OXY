# Lab 10
## The Lunar Lander

## Table of Contents
| Step   | Description                   | Points |
|--------|-------------------------------|--------|
| 0      | Lab assignment                                                                                       | 35     |
| 1      | Lunar Lander memory unit                                                                   (Part 1)  | 10     |
| 2      | Lunar Lander arithmetic unit                                                               (Part 1)  | 15     |
| 3      | Lunar Lander control unit                                                                  (Part 1)  | 15     |
| 4      | Implementing the Lunar Lander Display Unit (`ll_display`)                                  (Part 2)  | 10     |
| 5      | Testing and integrating all of the Lunar Lander into the top-level module (`lunarlander`)  (Part 2)  | 15     |
| -      | Total:                                                                                               | 100    |

**Submitting AI generated modules results in a -100% penalty**

## Instructional Objectives
- To learn about and practice Verilog implementations of common arithmetic operations.
- To learn about and practice implementing and integrating complex modules.
- To practice implementation of sequential state machines.

## Introduction
You have been tasked with the great responsibility of designing a lander headed for the Moon! We will have you implement adder/subtractor modules in order to realize an arithmetic logic unit for this lander, along with a control, memory, arithmetic and display unit over the course of this lab.  This unit, unlike the regular one that can be found in most CPUs, will be used to calculate the altitude, vertical velocity, and fuel of such a lander probe.

For the context of writing such a lander, we will make the following simplifying assumptions:

- The lander starts at some height over the Moon, and the gravity of the Moon, at 5 ft/s<sup>2</sup>, will cause the lander to start falling towards the ground.
- The force of gravity is counteracted by the lander's thrust setting, which can be set anywhere between 0 to 9 ft/s<sup>2</sup>. As a result, you could turn off the thrusters to free fall towards the Moon (0 ft/s<sup>2</sup>), or engage them at highest thrust (9 ft/s<sup>2</sup>).
- Your lander will either crash or land. It will crash if the downward lander velocity is larger than 30 ft/s or the thrust is higher than 5; otherwise, it will land. 

Video demonstration of the lab [here (src/lunarlander.webm)](src/lunarlander.webm)

**What is happening!?** The lunar lander starts 4500 feet above the Moon. The initial thrust is set to 4, and gravity is set to 5, so you start picking up speed at the rate of (4 - 5) = 1 ft/s<sup>2</sup>. As downward velocity increases, your altitude starts dropping. The thrust is then adjusted to 0, in order to maximize the effect of gravity on the lander, and therefore pick up speed faster.

Around the point where the velocity reaches -80 to -90 ft/s, we set a thrust of 5 ft/s<sup>2</sup> to counteract gravity, and therefore keep our velocity constant.

At 1500 ft, we set full thrust by setting it to 9 ft/s<sup>2</sup>, in order to start decreasing our downward velocity so that we don't crash due to our high velocity. Once we reach a downward velocity less than 30 ft/s, we can set thrust back to 5 to let the lander continue descent at a constant velocity.

Notice that when the altitude reaches a value near zero, the green light turns on to indicate that we have safely landed. If our velocity was greater than 30 ft/s, or the thrust was greater than 5 ft/s<sup>2</sup>, we would have crashed.

Understanding the physics behind this isn't terribly crucial to the experiment, since your main focus will just be the implementation of the physics itself. This is an example of a design where you may be asked to implement something you may not fully understand, so you should try to stick with the parameters given to you. 


# Submission Instructions

        Failure to follow any of these instructions will result in a ZERO for that part. Please read the instructions carefully.

All expected files for lab grading will be submitted on Gradescope in a zip file. The zip file should be named <YOUR_PURDUE_USERNAME>.zip .


> **⚠️ Attention: Read this!**
>
> You will receive a majority of points via checkoffs for this lab. However, you must still submit the following on Gradescope as proof of your work. Failure to do so will result in a loss of points even if you have received checkoffs.
>
> All files specified below must be included. There are two parts to your submission `Lunar Lander Part I` and `Lunar Lander Part II`. Note `Lunar Lander Part II` builds on `Lunar Lander Part I` and all of the files for `Lunar Lander Part I` must be included to receive a grade for `Lunar Lander Part II`. These files are necessary because we are grading your entire design, which builds on your work in `Lunar Lander Part I`. Submitting them ensures your work can be graded properly and that you don’t lose points due to missing dependencies.
>
> It is your responsibility to run the testbenches on eceprog and ensure your `Lunar Lander Part I` design is working before completing this lab.
>

## Expected files to submit on Gradescope

The .zip file mentioned above should contain **(files for both parts will be in the same zip)**:
- A `lab10.ipynb` with the answers for the assignment filled in. Make sure you read the assignment carefully, and answer all questions.

    **DO NOT UNDER ANY circumstance edit the last cell in that file you WILL be given a **ZERO**.**

- A file called `student_submission.json` is generated when you run your `lab10.ipynb`. This `.json` file will indicate your answers from the lab assignment. Confirm the `.json` you are submitting is generated by the `lab10.ipynb` and contains your intended answers for the lab assignment.

### Files required for `Lunar Lander Part I`:

- A file called `ll_memory.sv`, the file you created during the lab assignment when completing `Step 1: Implementing the Lunar Lander Memory Unit (ll_memory)`. Make sure this file contains your __ll_memory__ module only.

    Minimal example of what we are expecting the file to look like:
    ```verilog
    module ll_memory ...;
    // Your code goes here...
    endmodule
    ```

- A file called `ll_alu.sv`, the file you created during the lab assignment when completing `Step 2: Implementing the Lunar Lander Arithmetic Unit (ll_alu)`. Make sure this file contains your __ll_alu__ module only.

    Minimal example of what we are expecting the file to look like:
    ```verilog
    module ll_alu ...;
    // Your code goes here...
    endmodule
    ```

- A file called `ll_control.sv`, the file you created during the lab assignment when completing `Step 3: Implementing the Lunar Lander Control Unit (ll_control)`. Make sure this file contains your __ll_control__ module only.

    Minimal example of what we are expecting the file to look like:
    ```verilog
    module ll_control ...;
    // Your code goes here...
    endmodule
    ```

- A file called `bcd_arithmetic.sv`, the file you created during the lab assignment when completing `7) Read Submission Instructions and make sure you submit these files in the exact format asked for.` Make sure this file contains your all of your modules from the lab assignment. Submit only the modules. Do not turn in the top module that you used to test them. We'll give you a warning if there's a module missing or one named something we don't recognize.

Don't forget to run the modules against the testbenches in the lab10 folder as mentioned above.

Ensure that you make use of the testbenches to verify your work - if you submit anything with a syntax error, the autograder will not be able to read any of the other modules, and you will not get credit for the whole assignment.
    Minimal example of what we are expecting the file to look like:
    ```verilog
    module fa
    // Your code goes here...
    endmodule

    module fa4
    // Your code goes here...
    endmodule

    module bcdadd1 ...
    // Your code goes here...
    endmodule

    module bcdadd4 ...
    // Your code goes here...
    endmodule

    module bcd9comp1 ...
    // Your code goes here...
    endmodule

    module bcdaddsub4 ... 
    // Your code goes here...
    endmodule
    ```

### Files required for `Lunar Lander Part II`:
> **Note: To receive points for Part II you must submit all of the files for `Lunar Lander Part I`, as we are grading your entire design.**

- A file called `ll_display.sv`, the file you created when completing `Step 4: Implementing the Lunar Lander Display Unit (ll_display)`. Make sure this file contains your __ll_display__ module only.

    Minimal example of what we are expecting the file to look like:
    ```verilog
    module ll_display ...;
    // Your code goes here...
    endmodule
    ```

- A file called `lunarlander.sv`, the file you created during the lab assignment when completing `Step 5: Integrating all work into the top-level module (lunarlander)`. Make sure this file contains the entire top-level lunarlander module only. See the example below.

    Minimal example of what we are expecting the file to look like:
    ```verilog
    module lunarlander #(
      parameter FUEL=16'h800,
      parameter ALTITUDE=16'h4500,
      parameter VELOCITY=16'h0,
      parameter THRUST=16'h5,
      parameter GRAVITY=16'h5
    )(
      input logic hz100, reset,
      input logic [19:0] in,
      output logic [7:0] ss7, ss6, ss5, 
      output logic [7:0] ss3, ss2, ss1, ss0,
      output logic red, green
    );
      // CLOCK PRESCALER MODULE
      clock_psc ... (...);

      // KEYSYNC MODULE 
      keysync ... (...);

      // MEMORY
      ll_memory #(...) ... (...);

      // CONTROL MODULE
      ll_control ... (...);

      // ALU MODULE
      ll_alu #(...) ... (...);

      // DISPLAY MODULE
      ll_display ... (...);
    endmodule
    ```

Don't forget to run the modules against the testbenches in the lab10 folder (on eceprog) as mentioned above. Ensure that you make use test using the testbench on eceprog. If you submit anything with a syntax error, the autograder will not be able to read any of the other modules, and you will not get credit for the whole file.

## Step 0: Lab Assignment:
<!-- - Read module 4-A to 4-E on the lab notes page. -->
- Read the entire lab document.
- Do the [lab assignment](submission/lab10.ipynb) in the submission folder.
    - Like lab 9, there are testbenches available to test your adders from the lab assignment. Run the ece270-setup command to get the lab10 folder in which you can copy-paste and test your adders.

## The Lunar Lander

<div class="center flex-col">
    <img src="src/blockdiagram.png" style="width: 900px;">
    <p>Lunar Lander System Diagram</p>
</div>

For any large design, we must take into account the hardware we're using, how we can make use of the inputs and outputs for that hardware, and split functionality into different blocks to handle input, do some internal processing based on those inputs, and provide outputs.  Note the separation between memory and logic, which is quite similar to current CPUs.

From the video above, we observe that:
- The seven-segment displays are used to show one of the four lander quantities.
- Z/Y/X/W pushbuttons are used to select the quantity to be shown.
- 0-9 is used to select the thrust of the lander.
- The lander is capable of handling all that input while at the same time calculating the new altitude, velocity, and fuel and also tracking if it has crashed or landed.

Once we have this information, we start separating functionality into different blocks.  
- The inputs are pushbuttons, which are asynchronous inputs and therefore can cause setup violations if not properly synchronized.
- The outputs are seven-segment displays showing both numbers and letters.  We already have some modules to show numbers, so we need to write some extra logic to show those letters.
- In the middle, we need a way to store the quantity values for the lander, and a way to calculate the next values for the lander.  
- We will also need some logic to track if the lander has crashed or landed, and to stop changing values if it has.

This can be a long and lengthy process, which is why we've done it for you.  The result of such a process is this RTL (register-transfer-level) block diagram, which lays out our modules in a way that can be very clearly translated to Verilog.  These diagrams are usually the first step to writing any Verilog - we don't do that in this class as you need to get used to the syntax first.  You'll get used to drawing these for designs in ECE 33700 (you'll start small, of course!)

<div class="center flex-col">
    <img src="src/lunarlander.drawio.svg" style="width: 900px; filter:var(--img-dark)">
    <p>Lunar Lander RTL Block Diagram</p>
</div>
This lab is expected to be completed in one week. The complex design of the lunar lander has been organized into to parts/sections `Lunar Lander Part I` and `Lunar Lander Part II`. Instructions for both are explained in this lab document. In `Lunar Lander Part I`, we'll focus on implementing `ll_memory`, `ll_alu`, and `ll_control`, which are our core modules that implement the basic functionality for the lander. The remaining modules, `ll_display` and `lunarlander`, the latter of which will tie up all our prior modules together, will be implemented in `Lunar Lander Part II` (later in this lab).

Run the ece270 setup script (`~ece270/bin/setup`) to get the necessary files for testing your modules. Make sure to run this command for every day that you're working in the lab in order to get patches that may be issued to the Verilog make build system.

If you're on the simulator, copy the provided top.sv file into a new workspace, and enable File Simulation. You'll do most of your work in the lunarlander module, so start there!

In `Lunar Lander Part I` the substeps below cannot be tested individually since the entire design is tightly integrated. As a result, you'll need to actually finish all the substeps before simulating. Take extra care to follow the instructions, and try to look ahead to potential problems as you're following them - it could be that you have to define extra signals or buses not mentioned in the instructions. These unexpected situations may arise as you're writing code during a lab practical, and you should know how to fix them when they occur.

The `lunarlander` module header will be as follows:

```verilog
module lunarlander #(
  parameter FUEL=16'h800,
  parameter ALTITUDE=16'h4500,
  parameter VELOCITY=16'h0,
  parameter THRUST=16'h5,
  parameter GRAVITY=16'h5
)(
  input logic hz100, reset,
  input logic [19:0] in,
  output logic [7:0] ss7, ss6, ss5, 
  output logic [7:0] ss3, ss2, ss1, ss0,
  output logic red, green
);
endmodule
```

In case you have not seen them in use already, **parameters** are parts of the module definition that allow us to assign values names that you can then reference within the module.  We use parameters, not module ports, when we need to have **constant** values throughout our design that do not change when the module is etched in silicon - this makes it very easy to make **N-bit** counters, shift registers, or other such devices by defining a global parameter N.

Keep the syntax in mind - you will be asked to create parameters for the lower level submodules which will inherit the parameter values from the top `lunarlander` module.

In our case, we define ALTITUDE, VELOCITY, FUEL, THRUST and GRAVITY as parameters because we'll work with them as constants.  The altitude, velocity, fuel and thrust are all starting values for our lunar lander, and gravity, as you most likely know, is always a constant value.  We'll use 5 ft/s<sup>2</sup> (roughly the actual gravity of the Moon, about 5.33 ft/s<sup>2</sup>) for gravity.  **Therefore, when we reset our design on power-up, our internal registers will be set to these parameters.**

Take extra care to follow the instructions, and try to look ahead to potential problems as you're following them - it could be that you have to define extra signals or buses not mentioned in the instructions.  These unexpected situations may arise as you're writing longer designs like these, and you should know how to fix them when they occur.  Being proactive about your design by thinking ahead about what you need, how you need to implement the logic you have been asked, and how that logic will interact with logic from other submodules, will help a lot. 

## The Lunar Lander, Part I
### Step 1: Implementing the Lunar Lander Memory Unit (`ll_memory`)

As you saw in the lander above, we need to maintain the following quantities:
- Altitude, which is the height of the lander above the Moon's surface.
- Velocity, which is the speed of the lander towards or away from the Moon's surface.
- Fuel, which is the amount of fuel left in the lander.
- Thrust, which is the amount of thrust the lander applies to counteract the Moon's gravity.

All quantities will have their values stored in ten's complement BCD.  That means -1 will be represented as 0x9999, -2 will be 0x9998, etc.  0 will be represented as 0x0000, 10 as 0x0010, 329 as 0x0329 etc. 

The purpose of this module is to store these quantities, and accept updates to them on every clock edge when it is enabled.  The ports of this module are as follows:

| Port Name   | Direction | Width | Description              |
|-------------|-----------|-------|--------------------------|
| clk         | input     | 1     | The clock signal         |
| rst         | input     | 1     | Async reset signal       |
| wen         | input     | 1     | Enable writing values    |
| alt_n       | input     | 16    | New lander altitude      |
| vel_n       | input     | 16    | New lander velocity      |
| fuel_n      | input     | 16    | New lander fuel          |
| thrust_n    | input     | 16    | New lander thrust        |
| alt         | output    | 16    | Current lander altitude  |
| vel         | output    | 16    | Current lander velocity  |
| fuel        | output    | 16    | Current lander fuel      |
| thrust      | output    | 16    | Current lander thrust    |


The module parameters are as follows:

| Parameter   | Width | Description                        |
|-------------|-------|------------------------------------|
| ALTITUDE    | 16    | Initial lander altitude (16'h4500) |
| VELOCITY    | 16    | Initial lander velocity (16'h0)    |
| FUEL        | 16    | Initial lander fuel (16'h800)      |
| THRUST      | 16    | Initial lander thrust (16'h5)      |


On every rising edge of `clk`, the current quantities for the lander must be updated to the new values, but only if `wen` is asserted.  The new values will come from the arithmetic unit.  `rst` is an asynchronous reset, and should set the current values to the parameter values.

> **⚠️ Attention:**
>
> To run tests for this module, ssh to `eceprog` and save your code in the top.sv file located in the lab 10 folder (`~/Desktop/ece270/lab10`) and run `make PART=1 verify_ll_memory`. Checkoff/credit for this step will be given if you have passed all test cases.
>
> Do not change the default module parameters!  The testbench is expecting them.  If you need to change during testing, you should pass different values in the instantiation.
>

### Step 2: Implementing the Lunar Lander Arithmetic Unit (`ll_alu`)

We have the following ports for `ll_alu`:

| Port Name   | Direction | Width | Description              |
|-------------|-----------|-------|--------------------------|
| alt         | input     | 16    | Current lander altitude  |
| vel         | input     | 16    | Current lander velocity  |
| fuel        | input     | 16    | Current lander fuel      |
| thrust      | input     | 16    | Current lander thrust    |
| alt_n       | output    | 16    | New lander altitude      |
| vel_n       | output    | 16    | New lander velocity      |
| fuel_n      | output    | 16    | New lander fuel          |

`ll_alu` only has one parameter:

| Parameter   | Width | Description                        |
|-------------|-------|------------------------------------|
| GRAVITY     | 16    | Moon gravity (16'h5)               |

In this module, implement the following equations using your `bcdaddsub4` module from the lab assignment.

$$alt_c = alt + vel$$

$$
vel_c = vel - gravity + 
\begin{cases}
0, & \text{if } fuel = 0\\
thrust, & \text{otherwise}
\end{cases}
$$

$$ fuel_c = fuel - thrust $$

quantity<sub>c</sub> is meant to imply that this is the new calculated value for the corresponding quantity, eg. fuel<sub>c</sub> is the next calculated value of fuel that will be set in `fuel` on the next rising edge of the clock.  Create buses for any intermediate values you may need to store (eg. velocity requires that you use two instantiations of `bcdaddsub4` to calculate the new velocity).  Note that `bcdaddsub4` adds when `op` is 1'b0, and subtracts when `op` is 1'b1.

Take note that a lander cannot apply thrust if it does not have fuel!

Once you have four buses to hold the calculated values for altitude, velocity and fuel, **we cannot assign the values to the outputs** because we're still not done with all cases.  We need to add special cases for the following:

- If the calculated altitude is negative or 0, we need to set the new value of altitude (`alt_n`) to 0, and the new value of velocity (`vel_n`) to 0.  Otherwise set them to the corresponding calculated values.
- If the calculated fuel is negative or 0, we need to set the new value of fuel (`fuel_n`) to 0.  Otherwise set it to the calculated value. 

> **⚠️ Attention:**
>
> To run tests for this module, ssh into `eceprog` and save it in your top.sv file in your lab10 folder (`~/Desktop/ece270/lab10`) and run `make PART=1 verify_ll_alu`. Checkoff/credit for this step will be given if you have passed all test cases.
>
> Note that multiple modules can be in the same file for testing. You do not need to remove `ll_memory` from earlier.
>
> Do not change the default module parameters!  The testbench is expecting them.  If you need to change during testing, you should pass different values in the instantiation.
>

### Step 3: Implementing the Lunar Lander Control Unit (`ll_control`)

The control unit will handle the control signals for the lander - `crash`, `land` and `wen`.  The ports for this module are as follows:

| Port Name   | Direction | Width | Description                 |
|-------------|-----------|-------|-----------------------------|
| clk         | input     | 1     | The clock signal            |
| rst         | input     | 1     | Async reset signal          |
| alt         | input     | 16    | Current lander altitude     |
| vel         | input     | 16    | Current lander velocity     |
| land        | output    | 1     | Landed signal               |
| crash       | output    | 1     | Crashed signal              |
| wen         | output    | 1     | Memory write enable signal  |

This module has no parameters.  

For purposes of simplicity, we can say the lander has reached the ground when **(altitude + velocity)** is negative or 0.  (Use the `bcdaddsub4` module to calculate it, similar to the ALU module you wrote earlier).  If the current velocity is less than -30 ft/s (-40, -50, etc.) the lander is considered to have crashed.  Otherwise, it has landed.
- **This is tricky to do!**  You cannot say `vel < -30` because it is not in BCD form, and all values in Verilog are unsigned by default.  What is the ten's complement representation of -30 given 16 bits of storage?

The write enable is 1 as long as the lander has not already landed or crashed, and if `rst` is not being asserted.  We don't immediately set it to 1 because we want to wait for the new values to be calculated first before it gets saved to memory.

All outputs should only change on the rising edge of the clock - do not assign them combinationally!  Use next state logic to assign to the outputs.

> **⚠️ Attention:**
>
> To run tests for this module, ssh into `eceprog` and save it in your top.sv file in your lab10 folder and run `make PART=1 verify_ll_control`. Checkoff/credit for this step will be given if you have passed all test cases.
>  
---
At this point you have completed Part I of your Lunar Lander.
You will should have the following modules present in your `top.sv` file along with the three you wrote above:
- keysync
- clock_psc
- ssdec
- fa
- fa4
- bcdadd1
- bcdadd4
- bcdaddsub4
- bcd9comp1

Once you have all these modules implemented, you will implement the rest of the design in the next part (`Lunar Lander Part II`). Add the following to your top.sv to test your design: (make sure to remove any other module instances you may have added to your top module!)

```verilog
lunarlander ll (
    .hz100(hz100), .reset(reset), .in(pb[19:0]), 
    .red(red), .green(green),                       // for crashed/landed
    .ss0(ss0), .ss1(ss1), .ss2(ss2), .ss3(ss3),     // for values
    .ss5(ss5), .ss6(ss6), .ss7(ss7)                 // for display message
);
```

```verilog
module lunarlander #(
  parameter FUEL=16'h800,
  parameter ALTITUDE=16'h4500,
  parameter VELOCITY=16'h0,
  parameter THRUST=16'h5,
  parameter GRAVITY=16'h5
)(
  input logic hz100, reset,
  input logic [19:0] in,
  output logic [7:0] ss7, ss6, ss5, 
  output logic [7:0] ss3, ss2, ss1, ss0,
  output logic red, green
);
endmodule
```

## The Lunar Lander, Part II
Now we'll finish up the lunar lander by finishing our display unit, and integrating all the modules we've written so far into the `lunarlander` module.  We'll also test our design on the FPGA.

If you're working on the simulator, make sure to uncheck the box for "lunarlander.sv" under Workspace Settings (gear icon on the simulator workspace tab).  This will allow you to compile your own `lunarlander` module on the simulator.

### Step 4: Implementing the Lunar Lander Display Unit (`ll_display`)

Now that we have modules for the memory, ALU and control unit, we can implement the display unit. The display unit will take the current values of the lander (altitude, velocity, fuel and thrust) as well as the control signals (land and crash) and display them on the seven segment displays, and `green` and `red` LEDs. The ports for this module are as follows:

| Port Name   | Direction | Width | Description                                              |
|-------------|-----------|-------|----------------------------------------------------------|
| clk         | input     | 1     | Keypress clock signal                                    |
| rst         | input     | 1     | Async reset signal                                       |
| land        | input     | 1     | Landed signal                                            |
| crash       | input     | 1     | Crashed signal                                           |
| disp_ctrl   | input     | 4     | Requested display mode                                   |
| alt         | input     | 16    | Lander altitude                                          |
| vel         | input     | 16    | Lander velocity                                          |
| fuel        | input     | 16    | Lander fuel                                              |
| thrust      | input     | 16    | Lander thrust                                            |
| ss7,ss6,ss5 | output    | 3x8   | Seven segment displays (separate buses, not combined!)   |
| ss3...ss0   | output    | 4x8   | Seven segment displays (separate buses, not combined!)   |
| red         | output    | 1     | Red LED to indicate `crash`                              |
| green       | output    | 1     | Green LED to indicate `land`                             |

The module has no parameters.

Some guidance on how to implement this module:
- On reset, you should show "ALT XXXX" on the seven segment displays, and turn off the red and green LEDs.  XXXX is the value from `alt`, encoded as tens' complement BCD, and the `ALT` is hard-coded.  `ss4` is left blank, and as you will notice from the port header, it is not a port you can use.
- For values like velocity, fuel and thrust, where the value is smaller than 1000, you should ensure that the displays do not show leading zeroes and are blank.  Make use of the `ssdec` enable port to achieve this.
- `land` and `crash` can be directly connected to the `green` and `red` LEDs with no extra logic in between.
- Pressing Z should show altitude, Y should show velocity, X should show fuel, and W should show thrust.  You should not have to hold down the buttons - a single button press should show the display.  The display mode should be selected based on the **4-bit** `disp_ctrl` input.  Remember that pressing any buttons will cause a rising edge on `keyclk`, which comes from the `keysync` module you wrote in a prior lab.  Use that idea to create a clocked register that will change display modes based on which bit of `disp_ctrl` is 1.  If none of the bits are 1 when `keyclk` goes high, leave it at the current display mode (it could be that another button was pressed).  When asynchronously reset by `rst`, your display should show altitude.
- You have written `ssdec` in a previous lab, which takes a 4-bit input and converts it to a 7-bit output for a seven segment display.  You will need to instantiate four of these modules to convert the 4-bit inputs to the 7-bit outputs for `ss3-ss0`.
- You will need to show the words `alt`, `vel`, `gas` and `thr` for each of the display modes on `ss7-ss5`.  To avoid accidental mistakes with the bit patterns for the messages, we will simply provide them to you.  To show one of these messages on `ss7-ss5`, you can simply assign it without any extra decoding.

```verilog
24'b01110111_00111000_01111000  // ALT
24'b00111110_01111001_00111000  // VEL
24'b01101111_01110111_01101101  // fuel (says GAS)
24'b01111000_01110110_01010000  // thrust (says THR)
```

- Since velocity can be negative, you will need to display a minus sign in such cases.  Using your knowledge from lectures, design logic such that when the value being displayed is negative, it is inverted, with a minus sign (7'b1000000) displayed on `ss3`.  For example, if the value of `vel` is 9643, use the BCD modules you designed to convert it to a positive value (0x0 - 0x9643 = 0x357), and then show the minus sign so that the seven segment displays show `VEL -357`.
- The seven-segment displays should not wait to show the values, i.e. must not wait until a rising edge of the clock.  Since the value is going to a display output, there is no need to use a clocked register of any kind.  The testbench will run tests to check that it can change the value and have it reflect immediately on ss3-ss0 without waiting for a change in the clock.  
- It is likely that you may have some outputs not connected to anything (i.e. the decimal points of the seven-segment displays).  Exploit this fact by using them as debug bits, if you need to see the output of some intermediate signal.  You can also use the `green` and `red` LEDs as debug bits temporarily until you're ready to assign them to `land` and `crash`.


> **⚠️ Attention:**
>
> To run tests for this module, save it in your top.sv file in your lab10 folder and run `make PART=2 verify_ll_display`. Checkoff/credit for this step will be given if you have passed all test cases.
>

## Step 5: Testing and integrating all of the Lunar Lander into the top-level module (`lunarlander`)

We provided you with the module header for `lunarlander` above, but here it is again for convenience:

```verilog
module lunarlander #(
  parameter FUEL=16'h800,
  parameter ALTITUDE=16'h4500,
  parameter VELOCITY=16'h0,
  parameter THRUST=16'h5,
  parameter GRAVITY=16'h5
)(
  input logic hz100, reset,
  input logic [19:0] in,
  output logic [7:0] ss7, ss6, ss5, 
  output logic [7:0] ss3, ss2, ss1, ss0,
  output logic red, green
);
endmodule
```

For this step, you may find the block diagram helpful in implementing `lunarlander`.  (Labs in ECE 337 will have you draw this up *before* you write a line of Verilog.)

<!-- <div class="center flex-col"> -->
<!--     <img src="src/lunarlander.drawio.svg" style="width: 900px; filter:var(--img-dark)"> -->
<!--     <p>Lunar Lander RTL Block Diagram</p> -->
<!-- </div> -->
<!---->

We will give some clarifying explanations:
- For the `thrust_n` port on `ll_memory`, you will need to implement a clocked register that stores the value `{12'b0, keyout[3:0]}` into `thrust_n`, but only if `~keyout[4]` is low.  This is to ensure that pressing W/X/Y/Z does not accidentally change the thrust value!
- The block that says `{ keyout == 5'd19, ... keyout == 5'd16 }` is intended to go to the `disp_ctrl` port on `ll_display`.  This is to select the display mode based on whether Z/Y/X/W is pressed.  Inside `ll_display`, your clocked register that holds the currently selected display mode will use this to determine which mode to select, when `keyclk` goes high to indicate a button press.

To test your overall design, run it on the simulator. **Make sure you disable the provided `lunarlander` if you included it in the earlier step** (click the gear icon on your workspace settings and uncheck `lunarlander.sv`). You can watch the video from located at `lab10/src/lunarlander.webm` to get an idea for how your lander should operate.

> **⚠️ Attention:**
>
> Confirm the following to receive a checkoff:
>
> Do not change the default module parameters! The testbench is expecting them. If you need to change parameter values during testing, you should pass different values in the instantiation.
>
> To run test your lunar lander, save it in your top.sv file in your lab10 folder and run `make PART=2 verify_lunarlander`. Checkoff/credit for this step will be given if you have passed all test cases. A working design must complete the following:
>
> - When flashed or reset, the FPGA must show "ALT 4500", or whatever the altitude parameter has been set to.
> - Pressing 0 will set the thrust to 0, and pressing W will show the thrust.
> - Pressing X will show fuel, which should remain at its current value over time since we are not applying any thrust.
> - Pressing Y will show velocity, which should be continually decreasing.  When the value reaches -90, press 5 to stabilize the lander's descent (zero acceleration either way).
> - Go back to altitude with Z and wait until altitude correctly counts down to 1500.  Then, press 9 to counteract gravity (resulting in an acceleration of 4 ft/s<sup>2</sup>), and switch back to velocity with Y.  Wait until velocity reaches -30 or above, then press 5 to stabilize again.
> - Switch back to altitude, and wait until it reaches 0.  It must not go into a negative value.  On the clock cycle that "0" appears for altitude, the `green` LED must light up at the exact same time - it must not happen one clock cycle later!  You should still be able to switch displays - your fuel should be the value that it was when it landed (a non-zero value) and your altitude and velocity should remain at 0.
> - Reset with 3-0-W, and set thrust to 0 to let the lander free fall towards the ground.  Switch to velocity to watch the number continually decrease, and wait until the lander crashes.  The `red` LED must light up at the exact same time when velocity changes to 0, not one clock cycle later.
>
> You can flash your lunar lander onto the FPGA by running `make PART=2 cram`


___
*And that's a wrap on labs. __Congratulations on making it this far, and we hope you enjoyed the labs!__  We hope you learned a lot, and we hope you will continue to learn more about digital design and computer architecture in the future by taking ECE 337 and ECE 437.*

A small healing message [here](https://open.spotify.com/track/5zJWRDohBVAB1D4X41EIQ0?si=d57f187899e04cb5) for you to relax to after completing your last lab!
<!-- Credit to Niraj Menon for the song selection -->
___



