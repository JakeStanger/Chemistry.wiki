Perhaps you want to create your own periodic table of completely fictional elements, or perhaps you want to add isotopes of existing elements. This is the entire procedure:

1. Create a new class which extends the appropriate class:
For brand new non-radioactive elements, extend `Element`.
For brand new radioactive elements, extend `ElementRadioactive`.
For brand new elements which exist for back-end purposes (i.e. does not add to gameplay) extend `ElementSpecial`.
For isotopes of existing elements, simply extend the existing element (durr). For example `Hydrogen`.

2. Implement all of the required methods. Set them to the values you want. They should be self-explanatory, but here's an explanation anyway:

| Method                    | Explanation                                                                                                                                                      |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| giveName                  | The unlocalised name of the element. For example, `hydrogen`.                                                                                                    |
| giveSymbol                | The chemical symbol of the element. For example, `H`.                                                                                                            |
| giveGroup                 | The chemical group of the element. For example, `Group.TRANSITION_METAL`.                                                                                        |
| giveAtomicNumber          | The atomic number of the element (the number of protons).                                                                                                        |
| giveAtomicMass            | The atomic mass of the element (the number of protons and neutrons).                                                                                             |
| giveMeltingPoint          | The temperature at which the element turns from a solid to a liquid, in Celsius.                                                                                 |
| giveBoilingPoint          | The temperature at which the element turns from a liquid to a gas, in Celsius                                                                                    |
| giveElectronConfiguration | The number of electrons in each shell of the atom. For example, Lithium is `[2, 1]`                                                                              |
| giveHalfLife              | For radioactive elements only. The time it taken for half of substance made of this element to decay, in minutes I recommend googling this for more information. |