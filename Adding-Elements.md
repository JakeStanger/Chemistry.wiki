Perhaps you want to create your own periodic table of completely fictional elements, or perhaps you want to add isotopes of existing elements. This is the entire procedure:

1. Create a new class which extends the appropriate class:
For brand new non-radioactive elements, extend `Element`.
For brand new radioactive elements, extend `ElementRadioactive`.
For brand new elements which exist for back-end purposes (i.e. does not add to gameplay) extend `ElementSpecial`.
For isotopes of existing elements, simply extend the existing element (durr). For example `Hydrogen`.

2. Implement all of the required methods. Set them to the values you want. They should be self-explanatory, but here's an explanation anyway:

    | Method                    | Explanation                                                                                                                                                          |
    |---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | giveName                  | The unlocalised name of the element. For example, `hydrogen`.                                                                                                    |
    | giveSymbol                | The chemical symbol of the element. For example, `Li`.                                                                                                            |
    | giveGroup                 | The chemical group of the element. For example, `Group.TRANSITION_METAL`.                                                                                         |
    | giveAtomicNumber          | The atomic number of the element (the number of protons).                                                                                                        |
    | giveAtomicMass            | The atomic mass of the element (the number of protons and neutrons).                                                                                             |
    | giveMeltingPoint          | The temperature at which the element turns from a solid to a liquid, in Celsius.                                                                                 |
    | giveBoilingPoint          | The temperature at which the element turns from a liquid to a gas, in Celsius                                                                                    |
    | giveElectronConfiguration | The number of electrons in each shell of the atom. For example, Lithium is `[2, 1]`                                                                                |
    | giveHalfLife              | For radioactive elements only. The time it taken for half of substance made of this element     to decay, in minutes I recommend googling this for more information. |
    And that's it. Your element is now in-game, and can be found under the elements creative tab. There are a few recommended but optional steps which you should already know how to do from prior Forge modding.

3. Add your element to the list of elements. If you don't want your element to automatically be accessible by other addons you should skip this step. Otherwise:

    `Elements.addElement(myElement)`

4. Add a name to your element. Chances are, you don't want your element to show up as `item.element_myElement.name`, so you must create a language file. I recommend [this tutorial](http://www.minecraftforge.net/wiki/Localizing) for a guide on how to do that.

5. A) Add a texture to your element. To create the texture, you can either do this manually, or use [the method I used to create my elements](https://gist.github.com/JakeStanger/5375ff1eacce82107ac06edbeec8b190). Be warned that the method will not run if you just copy and paste it, but will require a few minor tweaks to the variables used. Your textures should be placed in `yourAssets\textures\items`. You can name the texture whatever you want, but it must be a `.png`<br>
   B) Since 1.8, every item requires a model rather than a texture, which means even if you want just a flat 2D texture you must create a .json file. Tools are available to do this for you, such as [this one](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-tools/2306983-1-8-json-generator), or you can just edit [the model code I used](https://gist.github.com/JakeStanger/889f2458fb9527eb181455af9cfd9509), which was generated from that program. Every model should be saved in `yourAssets\models\item` and *must* be called `element-myElement.json`, unless you plan on writing your own custom rendering code. Obviously make sure you update the code inside to reference your texture. You don't need to include the file extension.