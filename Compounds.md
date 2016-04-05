# Using the CompoundBuilder
It is recommended to use the structural formula for your compound. For example, while ethanol can be written as `C2H6O`, the structural formula is `CH2CH3OH`. This is not necessary, but is recommended for consistancy.
## The basics
To create a compound, you must use the CompoundBuilder class. This works using an internal buffer of elements, which are stored in order of insertion until you wipe them. 

1. Create a new instance of the CompoundBuilder. This is nice and straight-forward:
    
   `CompoundBuilder compound = new CompoundBuilder()`
   
2. Add the elements you want in your compound in the order you want them to appear

    `compound.putElement(myElement)` will put a single element<br>
    `compound.putElement(myElement, quantity)` will put the same element the number of times specified<br>
    `compound.putElement(myElementList)` will put a list of elements<br>
    `compound.putElement(myElementList, quantity)` will put a list of elements the number of times specified<br>

3. Create the compound:
    In most cases you will use `compound.createCompound(false)`. This will wipe the CompoundBuilder buffer, but if for whatever reason you wish to preserve the buffer you can instead pass `true` to the method. This method returns an ItemStack, which you can then do whatever you want with.

## More complex compounds
If your compound would be written in a factorised form (TNT `C₆H₂(NO₂)₃CH₃` for example), you must use the molecule marking system. This is so the factorisation method knows where molecules start and end. To use this system, call `compound.endMolecule()` after each molecule of the compound. It is not necessary to mark the end molecule. For example, the code for TNT would look like this:

	compound.putElement(Elements.getElement(EnumElement.CARBON), 6);
	compound.putElement(Elements.getElement(EnumElement.HYDROGEN), 2);
	compound.endMolecule();
	
	List<Element> nitrous = new ArrayList<Element>();
	nitrous.add(Elements.getElement(EnumElement.NITROGEN));
	nitrous.add(Elements.getElement(EnumElement.OXYGEN));
	nitrous.add(Elements.getElement(EnumElement.OXYGEN));
	
	compound.putElements(nitrous, 3);
	compound.endMolecule();

	compound.putElement(Elements.getElement(EnumElement.HYDROGEN));
	compound.putElement(Elements.getElement(EnumElement.HYDROGEN), 3);

# Using the CompoundNamer
If you want your compound to show up in-game with a localised name rather than its chemical formula, you must use the `CompoundNamer` class. The required methods are static, so you won't need to make an instance. The namer is very simple to use; you put a chemical formula and the unlocalised name to go with it Below is a description of each of the methods:

    | Method         | Explanation                                       |
    |----------------|---------------------------------------------------|
    | getName        | Gets the name for the given formula               |
    | getNames       | Gets the entire HashMap of names                  |
    | isFormulaInMap | Checks if the given formula is in the map         |
    | isNameInMap    | Checks if the given name is in the map            |
    | putName        | Puts the given formula and name pair into the map |

Once you have put a name in the map, it will be used instead of the chemical formula. Obviously you will also need to put the compound name into language files for it to be translated. Otherwise it will show up in game as `compound.myCompound`.