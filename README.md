# Can a plastic mold replace steel?

## Authors

Mehmet Necati Özyetiş, Ata Mustafa Saka, Abdurrahman Erdem Patır

**Thermal Performance Evaluation of Polymer-Based Rapid Tooling for Injection Molding**

ME 455 Manufacturing of Polymeric Structures, Project 3.4  
Middle East Technical University, Department of Mechanical Engineering

## About the project

In injection molding, molten plastic is pressed into a closed mold, cools until it is solid, and is ejected. The insert is the block of the mold that gives the part its shape. It is usually machined from steel, which can take months. For prototypes and small series it can also be 3D printed in plastic within a day. This is called rapid tooling.

A plastic insert conducts heat far worse than steel and softens at a much lower temperature. This project uses a simplified thermal simulation to compare two inserts under identical conditions:

- **P20 steel**, the conventional choice
- **Digital ABS**, a 3D-printed polymer

Also a seperate technical document is provided to explain in a detailed way even though it is not neccessary 

## Questions

1. How much longer does the part have to cool in a printed insert?
2. Does the mold surface become hotter than the printed insert can stand?
3. Does heat build up over repeated shots, and when does it settle?
4. How far can insert thickness, conductivity and cooling conditions help?

## Approach

- **Reference case:** a flat 2 mm ABS plate with a 5 mm insert and water cooling behind it. Only the insert material changes.
- **Hand calculations:** contact temperature, cooling time formula and thermal resistances.
- **Numerical model:** one-dimensional transient heat conduction through the part, the insert and the water side, written in Python with finite volumes and Crank–Nicolson time stepping.
- **Parametric study:** insert conductivity and thickness, water flow, water temperature and part thickness.
- **Repeated shots:** each shot starts from the temperatures that the previous one left in the insert.
- **Part shapes:** a two-dimensional version of the model covers ribs, boxes, thick spots, round bars and round cooling channels.
- **Independent check:** the reference case was also solved as a 3D finite element model in NX Nastran.

The model assumes instant filling, perfect contact and constant material properties. It predicts temperatures, not strength, wear or tool life. No experiments were made.

## Files

| File | Content |
|---|---|
| [ME455_Project_3.4_Report.pdf](ME455_Project_3.4_Report.pdf) ([Word](ME455_Project_3.4_Report.docx)) | Full report |
| [Presentation.pptx](Presentation.pptx) | Slides of the 7-minute talk |
| [Mold cooling simulator.html](Mold%20cooling%20simulator.html) | Interactive simulator of the two molds side by side |
| [NX Files](NX%20Files) | NX Nastran input files, models and solver output for both inserts |

## Simulator

GitHub shows the source of the HTML file instead of running it. Download [the file](Mold%20cooling%20simulator.html) and open it in a browser; there is nothing to install.

Choose a part shape and two insert materials, set the temperatures and thicknesses, then press **Start**. You can slow down, speed up or scrub through time.

