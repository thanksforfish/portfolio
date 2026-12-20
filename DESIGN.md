# adamallingham.com design system

The rules every change to this site follows, so it stays one simple piece.

## Color
- Background #0f1013. Text #f2f1ec. Quiet text #9298a3. Hairlines #262930.
- Four inks, in press order, one per tab: Print cyan #00a8e0, Brand magenta #e8288f,
  Web and app yellow #f5c800, About blue #7486ff.
- Color is only for direction: the line down the left side, the line under the tab bar,
  the line that reaches out to an open project, the arrow, and the picture number you are on.
  Never for fills, backgrounds or decoration.

## Lines
- One line runs down the left side from a small square by the name to a small square at the footer.
- Above the tabs it is gray. From the tab bar down it takes the open tab's color.
- Under the tab bar a colored line runs from the side line to the open tab.
- Hovering or opening a project draws a short line from the side line to that project.

## Type
- Display: Fraunces 500 to 600, soft corners on (SOFT 50). Headline, project titles, job titles, the
  email address. Chosen over Bodoni because its strokes are sturdy enough to read white on dark at phone size.
- Text: Hanken Grotesk 400 and 500. Body, labels, small caps.
- Only these weights are loaded.

## Layout
- Side margin clamp(20px, 7vw, 112px), content set in from the side line.
- An open project reads top to bottom along the line: description and facts first, then one
  picture at a time in a fixed-height frame set against the line, numbers and caption under it.
- No art on the first screen. Work appears once a project is opened.

## Motion
- The side line redraws downward when a tab changes. The headline fades between tabs.
- An open project fades in. Pictures fade when you change them.
- Nothing moves on its own. prefers-reduced-motion turns it all off. Works with no JavaScript.

## Weight budget
- Page HTML under 60 KB. Each image under 400 KB, loaded only when its project opens.
- No component or animation libraries.
