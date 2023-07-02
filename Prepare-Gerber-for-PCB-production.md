This documentation came from the official page of jlcpcb.com page on [link](https://support.jlcpcb.com/article/149-how-to-generate-gerber-and-drill-files-in-kicad).

## Generate gerber file

Select **File --> Plot**

### Select the format (gelber) and the output directory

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

> Note: deselect all the not mension options.

The final setting should looks like this:
![image](https://github.com/wil92/kicad-reference/assets/10768089/d015f443-67f3-4fe0-8a00-9afe9d6ad915)

### Generate files

Clik on the button **Plot**. If is ask for refill, you can chose fill and then the gerber file should be created in the output directory.

### Generate drill files

