# Creating a Preset for Pinky's AntiRecoil V1

Welcome to the guide for creating a preset in Pinky's AntiRecoil V1. Presets allow you to automate mouse movements, making repetitive tasks simpler and more efficient. Follow these steps to create and manage your own custom presets.

## Step-by-Step Guide to Creating a Preset

### Step 1: Open the Preset Editor

1. Launch the Pinky's AntiRecoil V1 program.
2. Click on the `Create Preset` button in the main GUI to open the Preset Editor.

### Step 2: Enter Movement Commands

1. In the Preset Editor, you will see a text box where you can enter commands for mouse movements.
2. The commands should be in the following format:
   - `START`: Indicates the beginning of the preset.
   - `(x, y)`: Moves the mouse by `x` pixels horizontally and `y` pixels vertically.
   - `END`: Indicates the end of the preset.

   Example:
   ```
   START
   (5, 7)
   (-2, 5)
   END
   ```
   - In this example, the mouse will move 5 pixels to the right and 7 pixels down, followed by moving 2 pixels to the left and 5 pixels down.

### Step 3: Save the Preset

1. After entering the movement commands, click on the `Save Preset` button.
2. You will be prompted to enter a name for the preset.
3. Once saved, the preset will be available in the main GUI under the list of available presets.

### Step 4: Load and Use the Preset

1. To use a preset, select it from the list in the main GUI.
2. Click on `Load Preset` to load it.
3. The preset will now be used to automate mouse movements when activated.

## Tips for Creating Effective Presets

- **Start Simple**: Begin with small, simple movements to get a feel for how the automation works.
- **Test and Adjust**: Test your presets to ensure they perform as expected. Adjust the coordinates if necessary.
- **Use Meaningful Names**: Give your presets descriptive names so you can easily identify their purpose later.

## Example Preset

Here is an example of a simple preset that can be used to simulate a zigzag pattern:
```
START
(10, 0)
(-10, 5)
(10, 0)
(-10, 5)
END
```
- This will move the mouse in a zigzag pattern, alternating between right and left movements while moving down.

## Troubleshooting

- **Invalid Format Error**: Ensure that your preset starts with `START` and ends with `END`. Each movement should be in the form `(x, y)`.
- **Mouse Not Moving**: Make sure the preset is properly loaded, and the program is running without being paused.

## Further Assistance

If you encounter any issues or have questions, feel free to create an issue on our [GitHub repository](https://github.com/LopeKinz/mouseflow_presets/issues). We are happy to help!

