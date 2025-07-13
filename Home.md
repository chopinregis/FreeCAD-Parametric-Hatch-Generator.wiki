# Macro Parametric Hatch Generator

<img src="https://raw.githubusercontent.com/chopinregis/FreeCAD-Parametric-Hatch-Generator/159be93b475efd83fa7b776fc29de64e92635093/HatchGenerator_Icon.svg" width="128">

## Description

The **Parametric Hatch Generator** is a powerful macro for creating complex 2D hatch patterns on faces within FreeCAD. It creates a fully parametric `Part::FeaturePython` object, which means all hatch properties (like scale, rotation, and pattern type) remain editable in the Property View even after creation.

This tool is designed for architects, engineers, and designers who need to apply detailed surface patterns for technical drawings, material representation, or artistic designs.

<img src="https://github.com/chopinregis/FreeCAD-Parametric-Hatch-Generator/blob/main/images/Freecad_Hatch_Generator.jpg?raw=true" width="600">
*(The main dialog of the Hatch Generator)*

## Features

-   **Large Pattern Library:** Comes with over 100 built-in patterns, including standard drafting hatches (lines, crosshatch), material textures (wood, concrete), geometric designs, and fractals.
-   **Fully Parametric:** The generated hatch is a proper FreeCAD object. You can go back and change any parameter at any time.
-   **Custom Patterns:** Use any 2D FreeCAD object (like a Sketch, Draft object, or DXF import) as a custom pattern.
-   **Multi-Object Support:** Apply a hatch to multiple base shapes at once, use multiple objects to form a single pattern, and cut areas out using subtraction objects.
-   **Advanced Distribution Modes:**
    -   **Seamless Tiling:** Fills an area with a repeating pattern.
    -   **Grid:** Places the pattern in a regular grid with defined spacing.
    -   **Radial & Concentric:** Arranges patterns in circles or rings.
    -   **Random:** Distributes patterns randomly within the base area.
    -   **Adaptive:** Places patterns along the edges of the base shape.
-   **Extensive Variation Controls:** Add realism and complexity by randomizing the placement, scale, rotation, spacing, and color of each pattern tile.
-   **User-Friendly GUI:** A comprehensive tabbed dialog makes it easy to access all settings and preview the results before creation.

## Installation

This macro is available through the FreeCAD **Addon Manager**.
1.  Go to **Tools → Addon Manager**.
2.  Select the **Macros** tab.
3.  Find **"Hatch Generator"** in the list and click **Install**.
4.  Restart FreeCAD.

The macro will now be available in your **Macro → Macros...** menu.

## How to Use

1.  **Launch the Macro:** Run the macro from the Macro menu. The Hatch Generator dialog will appear.
2.  **Select a Base Shape:** In the "Main" tab, choose the object you want to apply the hatch to from the "Base Shape" dropdown. You can also select objects in the 3D view and click "Pick Base Shape from Selection".
3.  **Choose a Pattern:**
    -   For **Built-in** patterns, select "Built-in" as the Pattern Source and choose a pattern from the list.
    -   For **Custom** patterns, select "Custom" as the Pattern Source and choose your 2D pattern object from the "Custom Pattern" list.
4.  **Adjust Parameters:**
    -   Use the **Distribution Mode** to control how the pattern is arranged.
    -   Set the **Pattern Scale**, **Rotation**, and **Spacing**.
    -   Use the controls in the **"Advanced"** tab for randomization, performance limits, and other fine-tuning.
5.  **Create the Hatch:**
    -   Click **"Preview"** to generate a temporary shape to see how your settings look.
    -   Click **"Create Parametric Hatch"** to create the final, editable hatch object.

## Script

The source code is hosted on GitHub:
[https://github.com/chopinregis/FreeCAD-Parametric-Hatch-Generator](https://github.com/chopinregis/FreeCAD-Parametric-Hatch-Generator)

## Dependencies

-   The macro works out-of-the-box for most patterns.
-   An **optional** dependency on the `scipy` Python library is required to use the "Voronoi" and "VoronoiMesh" patterns. If `scipy` is not installed, the macro will still function but will print a warning if those specific patterns are selected.