```
let cellArray = [];
let rowArray = [];
let chosenPatternSave;

// Finds the needed cells for the width
for (let iWidth = 20; iWidth <= window.innerWidth - 40; iWidth = iWidth + 20) {
  cellArray.push(
    <Cell key={iWidth / 20 - 1} className={iWidth / 20 - 1}></Cell>
  );
}

// Finds the needed cells for the height
for (
  let iHeight = 20;
  iHeight <= window.innerHeight - 40;
  iHeight = iHeight + 20
) {
  rowArray.push(
    <div key={iHeight / 20 - 1} className={`${iHeight / 20 - 1} row`}>
      {cellArray}
    </div>
  );
}
```

Dit maakt een array aan met daarin rijen in de vorm van divjes en cells in de vorm van de Cell component. Het laat aan de bovenkant 40 pixels over voor de header.

```
const Grid = () => {
  // Takes the chosenpattern and the json file and makes the chosen pattern
  const { chosenPattern } = React.useContext(GridContext).chosenPatternObject;
  const patternJSON = React.useContext(GridContext).patternJSON;
  React.useEffect(() => {
    if (chosenPatternSave !== chosenPattern) {
      drawPattern(chosenPattern, patternJSON);
      chosenPatternSave = chosenPattern;
    }
  });

  return <div className="Grid">{rowArray}</div>;
};
```

Zodra de site wordt geladen of de chosenpattern verandert wordt de [drawPattern](https://github.com/Daan-Zwarthoed/frontend-applications/wiki/drawGridPattern) functie getriggered. React.useEffect() zorgt evoor dat het niet wordt geactiveerd voordat het hele grid is geladen.