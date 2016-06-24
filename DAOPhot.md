DAOPhot is a tool to do profile fitting photometry, which is useful in crowded fields. It can be a complicated tool to use, but sometimes is the only tool that will produce correct results. This page describes how to use DAOPhot from start to finish. There is a standalone version of DAOPhot, but there is also a version contained in IRAF, which is nice. 

# Setting up Paramter Files (under construction)

# Creating PSF

Creating a good PSF is the most important part of using DAOPhot. To do this, you'll need to create a list of PSF stars that DAOPhot will combine to make the PSF. You can either run the following tasks from the command line, or create a script. I prefer to create an IRAF script, since it is easier and doesn't involve using `epar` a bunch on the following commands.

```
daofind image datapars=datapars.par 
phot image datapars=datapars.par photpars=photpars.par fitskypars=fitskypars.par
pstselect image datapars=datapars.par daopars=daopars.par interactive=n0
```

You can do interactive mode on pstselect if you want, but I didn't have much luck getting it to work properly. I manually selected stars afterward. Note that the `daofind`, `phot`, and `pstselect` commands output catalogs that are named by DAOPhot. If you want to name them yourself, you can do that by passing in the appropriate parameters. 

This process creates a catalog of the objects most likely to be stars in your image, which is stored in the output of the `pstselect` command. They may not be good, though, so we should go through them manually to verify. It can be helpful to create regions files from the `pstselect` output, so I wrote a Python code snippet to do that.

``` python
from astropy import table
stars = table.Table.read(pst_output, format="ascii")
with open("pstselect.reg", "w") as reg:
    for line in stars:
        reg.write("circle {} {} 12".format(line["XCENTER"], line["YCENTER"]) + " #text={" + str(line["ID"]) + "}\n")
```
That last line is ugly since formatting when `{}` are involved is tricky. It makes circles around the stars, labeled with their ID. If you want to adjust the size, change the `12` if the beginning of the last time to whatever you want.

You can then open the image in DS9, and load the regions file. When doing this, it can be helpful to open the same image in two frames with different scaling. Having one zscale, and another minmax with log scaling, provides a good way to see both the small details around objects on the zscale frame, as well as the absolute brightness on the minmax frame. This shows what that might look like. 

![](https://github.com/UMKCgeg/Wiki/blob/master/wiki_images/DAO_DS9_star_selection.png)

Then verify each star visually and with imexam (especially the radial plot) to see that is is unsaturated, actually a point source, and not contaminated by other objects. Make a copy of the `pstselect` output file, then delete objects from it that you deem to be not proper stars. The ID is in the regions file, which should make that process easy. 

Once we have a clean selection of stars, we can simply run the `psf` command, using our manually selected pst output file. You can put this one line in an IRAF script, or epar the `psf` command to the proper parameters.

```
psf image pstfile=manual_pst.cat datapars=datapars.par daopars=daopars.par interactive=no
```

This will create our PSF file. The file isn't quite what you would expect. All the info about the shape of the PSF is in the header of the file, while the data (that would show up in DS9, for example) holds the residuals of the average PSF from the model. 

# Doing Photometry (under construction)
