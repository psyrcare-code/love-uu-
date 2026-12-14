Create a single-file static website (index.html, no frameworks, no external libraries) that shows a heart made entirely of the words "I love you" in many different languages.

Visual design:
- Full-screen page, no scrollbars, background #060208 (near-black).
- Text only, in Arial, in different shades of red (#ff1e2d, #e01b2a, #c4161f, #ff4d5a, #a31019, #ff6b73), picked at random per word.
- Words in varied font sizes (about 0.8x to 1.3x of a base size that scales with the screen), so the heart looks textured.
- Use at least 30 languages and scripts, e.g. "Ich liebe dich", "Te amo", "I love you", "Je t’aime", "Ti amo", "Aku cinta kamu", "愛してる", "사랑해", "我爱你", "Я тебя люблю", "Seni seviyorum", "Kocham cię", "Σ’ αγαπώ", "أحبك", "אני אוהב אותך", "मैं तुमसे प्यार करता हूँ", and so on.

Heart shape and layout (important):
- Use the classic parametric heart curve: x = 16·sin³(t), y = 13·cos(t) − 5·cos(2t) − 2·cos(3t) − cos(4t). Scale it to about 92% of the viewport, centered, keeping its proportions.
- It must be clearly heart-shaped: two rounded lobes, a visible dip at the top center, and a point at the bottom.
- Build it row by row. For each row, use point-in-polygon testing against the heart outline to find every horizontal segment inside the heart (two separate segments in the top lobes, one below the dip).
- In each segment, pack random words using canvas measureText for widths, then spread the words evenly so the row reaches both edges of the heart. This gives crisp, clean edges.

Animation:
- Each word starts invisible and 34px lower, then fades in and rises into place over about 0.8s with an ease-out transition.
- Each word starts at a random time within 10 seconds, so the heart builds up gradually.
- Clicking or tapping the page replays the animation with a fresh random layout.
- Rebuild the layout (debounced) when the window is resized.

Technical requirements:
- Position each word as an absolutely positioned span inside a full-size container.
- Mobile friendly: include <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">.
- Everything (HTML, CSS, JS) in one index.html file, ready to host on GitHub Pages.
