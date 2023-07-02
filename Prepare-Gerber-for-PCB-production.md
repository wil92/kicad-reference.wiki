This documentation came from the official page of [jlcpcb.com](https://jlcpcb.com) page on the [link](https://support.jlcpcb.com/article/149-how-to-generate-gerber-and-drill-files-in-kicad).

## Generate Gerber file

Select **File --> Plot**

### Select the format (Gelber) and the output directory

![image](https://github.com/wil92/kicad-reference/assets/10768089/e3f32e71-dce9-4c50-8a73-88f04933b5fe)

### Select the layers

- F.Cu
- B.Cu
- F.Paste
- B.Paste
- F.Silkscreen
- B.Silkscreen
- F.Mask
- B.Mask
- Edge.Cuts

For more than one layer PCB select also the layers: *In1.Cu, In2.Cu, etc*.

### General options

- Check **Plot reference designators** option.
- Check **Check zone fills before plotting** option.

### Gerber Options

- Check **Use Protel filename extensions** option.
- Check **Subtract soldermask from silkscreen** option.

> Note: deselect all the not mentioned options.

The final setting should look like this:
![image](https://github.com/wil92/kicad-reference/assets/10768089/d015f443-67f3-4fe0-8a00-9afe9d6ad915)

### Generate files

Click on the button **Plot**. If is ask for a refill, you can choose to fill and then the Gerber files should be created in the output directory.

### Generate drill files

In the same dialog to generate the Gerber files you can select the option **Generate Drill Files**, this will open a new dialog.

**Check the options:**
- **Use alternate drill mode**
- **Absolute**
- **Millimeters**
- **Decimal format**
- **Gerber X2**

![image](https://github.com/wil92/kicad-reference/assets/10768089/c3d3f17c-607c-445d-a16d-242cb4930009)

Click on the button **Generate Drill File** and all the files will be saved in the output folder.

### Generate Drill Map File

In the same dialog as before instead of the **Gemerate Drill File**, click on the button **Generate Map File**.

This drill map file provides additional information for drill holes, it is for human reading, it indicates which holes are plated and which are not, it also indicates total slotted holes. More information, less probability of error.
