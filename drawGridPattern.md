```
// Takes the chosen pattern and activates the function neccasery for making it happen
export default function drawPattern(chosenPattern, patternJSON) {
  clearPattern();
  nextCell = document.querySelector(".Grid").children[0].children[0];
  patternJSON.forEach((pattern) => {
    if (pattern.pattern === chosenPattern) {
      nextCellActivator(pattern.start, false);
      nextCellActivator(pattern.path, true);
    }
  });
}
```
Dit kijkt welk patroon de user heeft gekozen en activeert de maker functie van dat patroon. Hij doet eerst start. dus vanaf welk startpunt het moet renderen en dan maakt hij het patroon zelf.

```
// This function contains the loop for making the patterns posible
function nextCellActivator(patternStartOrPath, doRepeat) {
  let patternDone = false;
  for (let iPatternRepeat = 0; iPatternRepeat < 1000; iPatternRepeat++) {
    if (!doRepeat) iPatternRepeat = 1001;
    // eslint-disable-next-line no-loop-func
    patternStartOrPath.forEach((step) => {
      if (!patternDone) {
        for (let i = 0; i < step.amount; i++) {
          const returntedNextCell = returnNextCellActivator(step);
          if (returntedNextCell) {
            nextCell = returntedNextCell;
            if (!step.display) nextCell.classList.add("patternLine");
          } else if (step.display) {
            patternDone = true;
            iPatternRepeat = 10001;
          } else {
            step.amount = 10001;
          }
        }
      }
    });
  }
}
```
Het patroon wat meegegeven wordt wordt doorheengeloopd met de iPatternRepeat for loop. Als je niet wil loopen dus doRepeat false is wordt deze loop gecanceled. Daarna wordt er door elke step heen geloopt. Van elke stap wordt de stap uitgevoerd tot er een muur geraakt wordt. Als er een muur geraakt wordt en step.display er is wordt de loop gestopt. Step.display verwijst naar een gedeelte van de loop die niet geshowed wordt. Als dat niet verder kan wil ik dat de loop stopt. Als step.display er niet is wil ik dat hij stopt met deze stap maar nog wel verder gaat met de loop.

```
// Check the return of the next cell if that doesnt exist checks if you gave an alternative path
function returnNextCellActivator(step) {
  const returntedNextCell = returnNextCell(step.path);
  if (returntedNextCell) {
    return returntedNextCell;
  } else if (step.elsePath) {
    return returnNextCell(step.elsePath);
  }
}
```
Dit geeft de stap mee en kijkt dan of de volgende stap bestaat. Als dat niet zo is kijkt die of er nog een alternatief pad is gegeven en of die bestaat. Als dat ook niet zo is returned hij dus niks en wordt de loop beindigd.

```
// Takes a direction from the last cell and returns the cell that is in that direction
function returnNextCell(path) {
  switch (path) {
    case "right":
      if (nextCell.nextSibling) return nextCell.nextSibling;
      break;
    case "left":
      if (nextCell.previousSibling) return nextCell.previousSibling;
      break;
    case "up":
      if (nextCell.parentElement.previousSibling)
        return nextCell.parentElement.previousSibling.children[
          nextCell.className.split(" ")[0]
        ];
      break;
    case "down":
      if (nextCell.parentElement.nextSibling)
        return nextCell.parentElement.nextSibling.children[
          nextCell.className.split(" ")[0]
        ];
      break;
    case "upRight":
      if (nextCell.parentElement.previousSibling)
        return nextCell.parentElement.previousSibling.children[
          +nextCell.className.split(" ")[0] + 1
        ];
      break;
    case "upLeft":
      if (nextCell.parentElement.previousSibling)
        return nextCell.parentElement.previousSibling.children[
          nextCell.className.split(" ")[0] - 1
        ];
      break;
    case "downRight":
      if (nextCell.parentElement.nextSibling)
        return nextCell.parentElement.nextSibling.children[
          +nextCell.className.split(" ")[0] + 1
        ];
      break;
    case "downLeft":
      if (nextCell.parentElement.nextSibling)
        return nextCell.parentElement.nextSibling.children[
          nextCell.className.split(" ")[0] - 1
        ];
      break;
    default:
      return;
  }
}
```
Deze functie neemt een richting en geeft de volgende cell terug in die richting als hij bestaat.

```
// Clears the pattern you had last
function clearPattern() {
  document.querySelectorAll(".patternLine").forEach((element) => {
    element.classList.remove("patternLine");
  });
}
```
Dit verwijdert het patroon dat er nu is.