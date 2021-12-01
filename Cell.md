```
// Starts bubbling the square or toggles the pattern line.
function clickEventStart(event) {
  if (chosenMode === "pattern") {
    event.target.classList.toggle("patternLine");
  } else {
    const randomColor = randomRGB();
    if (transitioningElementsArray.includes(event.target.style.backgroundColor))
      transitioningElementsArray.splice(event.target.style.backgroundColor, 1);
    transitioningElementsArray.push(randomColor);
    let neighbours = getNeighbours(event.target);
    let nextNeighbours = [];

    // Changes clicked targets color
    if (
      !event.target.classList.contains("patternLine") &&
      !transitioningElementsArray.includes(event.target.style.backgroundColor)
    )
      event.target.style.backgroundColor = randomColor;

    for (let iGrowAmount = 0; iGrowAmount < chosenGrowAmount; iGrowAmount++) {
      // Set timeout ensures it grows 1 by 1
      // eslint-disable-next-line no-loop-func
      setTimeout(() => {
        neighbours.forEach((element) => {
          if (element) {
            nextNeighbours.push(...getNeighbours(element, randomColor));
          }
        });
        neighbours = nextNeighbours;
        nextNeighbours = [];
        if (iGrowAmount === chosenGrowAmount - 1 || !neighbours[0]) {
          transitioningElementsArray.splice(randomColor, 1);
        }
      }, 50 * iGrowAmount);
    }
  }
}
```
Als je gekozen mode pattern is toggled hij de pattern als je er op klikt. Als je mode bubble is gaat hij bubblen met een random kleur. Hij loopt dan even veel als de grootte die jij wilt hebben. En zet voor elke loop een timeout zodat het 1 bij 1 groeit. Elke keer activeert hij dan getNeighbours die alle neighbours van elk element pakt.

```
// Gets all the neighbours
function getNeighbours(target, randomColor) {
  newNeighboursArray = [];
  addElementOrNot(target.nextSibling, randomColor); // Right
  addElementOrNot(target.previousSibling, randomColor); // Left
  if (target.parentElement.nextSibling) {
    addElementOrNot(
      target.parentElement.nextSibling.children[target.className.split(" ")[0]],
      randomColor
    ); // Bellow
  }
  if (target.parentElement.previousSibling) {
    addElementOrNot(
      target.parentElement.previousSibling.children[
        target.className.split(" ")[0]
      ],
      randomColor
    ); // Above
  }
  return newNeighboursArray;
}
```
Dit activeert de addElementOrNot functie voor links, rechts, boven en onder en returned dan de array die daar uit komt.


```
// All the checks if the element should be added or not
function addElementOrNot(element, randomColor) {
  if (element) {
    if (
      element.style.backgroundColor ||
      element.classList.contains("patternLine")
    ) {
      if (
        element.style.backgroundColor !== randomColor &&
        !element.classList.contains("patternLine") &&
        !transitioningElementsArray.includes(element.style.backgroundColor)
      ) {
        element.style.backgroundColor = randomColor;
        newNeighboursArray.push(element);
      }
    } else {
      element.style.backgroundColor = randomColor;
      newNeighboursArray.push(element);
    }
  }
}
``` 
Dit checkt of de buurman toegevoegd mag worden. Het checkt of de buurman bestaat, of de buurman dezelfde kleur heeft, een patroon element is en als het een andere bubbel is of het niet nog aan het groeien is met de transitioningelementsarray.
```
// Returns a random rgb
// https://stackoverflow.com/questions/23095637/how-do-you-get-random-rgb-in-javascript
function randomRGB() {
  const randomBetween = (min, max) =>
    min + Math.floor(Math.random() * (max - min + 1));
  const r = randomBetween(0, 255);
  const g = randomBetween(0, 255);
  const b = randomBetween(0, 255);
  return `rgb(${r}, ${g}, ${b})`;
}
```
Dit maakt een random rgb kleur aan. Ik heb dit gestolen van [stackoverflow](https://stackoverflow.com/questions/23095637/how-do-you-get-random-rgb-in-javascript)