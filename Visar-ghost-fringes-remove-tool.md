### This page should explain how to remove ghost fringes in visar data.

Sometimes, in visar experiments you get an interference between the surface you want to measure the velocity and a rear window. ![image with ghost fringes](https://raw.githubusercontent.com/iltommi/neutrino-tutorials/master/images/ghost-fringes.png)
In this image you can see (highlighted by the rectangle) the region in which the ghost fringes appear. For this image we're not interested in the vertical fringes but we want to highlight the "moving ones" i.e. the real signal that has been partially hided by the ghosts.

In this case you can use the "Ghost" window under Analysis Menu. It will pop-up a pan and you will see a rectangle in the image window. ![Ghost pan window](https://raw.githubusercontent.com/iltommi/neutrino-tutorials/master/images/ghost-pan.png)

Now the workflow is like this:

1) You need to provide the interfringe and angle orientation of the ghost fringes. You can use the guess button in the toolbar (it it can't find the ood interfringe you can either change the "weight" spinbox or select a different region). Pay attention that the angle is 0˚ (or 180˚) for vertical fringes and 90˚ (or -90˚) for horizontal fringes.

2) choose the "thickness" of the ghost and the signal. This is the "correleation" of the fringes. It is usually high for the ghost (which are usually straight) and small for the real signal hided by the ghosts.

3) choose an angle for the filter. Pay attention that this angle must reflect the orientation of your signal fringes it it usually something like 50-70˚

