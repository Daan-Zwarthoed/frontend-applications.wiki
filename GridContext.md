```
function fakeCall() {
  return patternJSONImported;
}

export const GridContextProvider = ({ children }) => {
  const [chosenGrowAmount, setChosenGrowAmount] = React.useState(5);
  const [chosenPattern, setChosenPattern] = React.useState("zigzag");
  const [chosenMode, setChosenMode] = React.useState("bubble");
  const patternJSON = fakeCall();

  const chosenGrowAmountObject = React.useMemo(
    () => ({ chosenGrowAmount, setChosenGrowAmount }),
    [chosenGrowAmount]
  );

  const chosenPatternObject = React.useMemo(
    () => ({ chosenPattern, setChosenPattern }),
    [chosenPattern]
  );

  const chosenModeObject = React.useMemo(
    () => ({ chosenMode, setChosenMode }),
    [chosenMode]
  );

  return (
    <GridContext.Provider
      value={{
        chosenGrowAmountObject,
        chosenPatternObject,
        chosenModeObject,
        patternJSON,
      }}
    >
      {children}
    </GridContext.Provider>
  );
};
```
Dit is de grid context. Waarin ik de gekozen grootte van de bubbel, het gekozen patroon en de gekozen modus van bubbelen of patroon aanpassen meegeef. Ook geef ik het patroon json file mee. Dit had niet perse hierin gehoeven maar ik vond het wel goed practice om het wel te doen.