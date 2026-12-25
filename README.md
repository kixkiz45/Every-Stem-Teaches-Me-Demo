# Every Stem Teaches Me

A garden story for one or two players on a shared keyboard. Over six visits, Martha and her granddaughter Luz arrange flowers, tend an apple tree and figure out what they’ve misunderstood about each other.

![Every Stem Teaches Me title screen with Martha and Luz in the garden](docs/screenshots/cover.jpg)

**[Play the free demo](https://kixkiz45.github.io/every-stem-teaches-me-demo/)** · [Full game gallery](#inside-the-game) · [How the demo works](#how-the-demo-works)

The demo is a short solo adaptation of the first visit. Choose what to do with a chipped cup, select two flowers to swap them, then tie the bouquet. Play again to see how the other choice changes the clues. The six-visit game and shared keyboard mode are in the private build.

## Why I built it

My studies in social psychology made me curious about how easily two generations can misread each other, even in a close family. I designed Every Stem Teaches Me to support older adults as they navigate aging and stay connected with younger family members. The shared puzzles give both players a reason to slow down, ask questions and see a familiar story from someone else’s perspective.

In the first visit, Martha has kept a chipped cup that Luz used as a child. Luz is surprised. She thought her grandmother only kept perfect things. Do you put the cup in the window or give it a new handle?

I wanted both players to have a reason to listen. Each character brings a different clue to the flower puzzle, and the arrangement has to work for both of them. There’s no timer, so you can stop and talk about what you’d keep and why.

## Inside the game

| The chipped cup | A bouquet for two |
| --- | --- |
| ![Martha and Luz share their memories of the cup before choosing what to do with it](docs/screenshots/story.jpg) | ![Six flowers and two sets of clues for arranging them](docs/screenshots/puzzle.jpg) |
| Hear both sides before choosing what happens next. | Swap stems until both sets of clues fit. Ask for a hint whenever you like. |
| **The little loom** | **The apple tree** |
| ![A weaving shuttle and four yarn colors on the loom](docs/screenshots/loom.jpg) | ![The apple tree beside the house with options to water it or sit together](docs/screenshots/tree.jpg) |
| Take turns choosing colors and weaving a keepsake. | Revisit the tree to see how the relationship has changed. |

| **Around the house** | **In the glasshouse** |
| ![Rooms in Martha’s house lit up at night](docs/screenshots/house.jpg) | ![A coral flower named Harbor Lace grown in a pot](docs/screenshots/glasshouse.jpg) |
| Pick a room to visit between conversations. | Cross flowers and care for seedlings in three persistent pots. |
| **A question for two** | **The long table** |
| ![Two players reveal what they would take to a new city](docs/screenshots/notes.jpg) | ![Supper plans and a guest list at the end of the story](docs/screenshots/supper.jpg) |
| Choose your answers privately, then turn the cards over together. | Plan a family supper. A letter brings back details from your choices. |

## How the demo works

This standalone preview uses HTML, CSS and JavaScript. The flowers are drawn on canvas. The first decision changes which flower goes at the edge and which one belongs beside it. Each branch has two valid arrangements.

To play offline, download the repository ZIP, extract it and open `index.html`. The demo uses no server, account or saved progress. The gallery above shows the full game.
