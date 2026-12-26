# Screen Answers

A bookmark that floats a box over the page you're on, reads the page's text, shows answers from Claude and fills them in. It never submits the page.

## Add it

1. Open `bookmark.txt` here and click **Copy raw file**.
2. In Chrome or Edge, press Ctrl+Shift+B to show the bookmarks bar under the search bar.
3. Right-click the bar and choose **Add page** (Chrome) or **Add this page to favorites** (Edge), then edit the new bookmark.
4. Name it `Answers`, delete the URL and paste what you copied.
5. Near the start of the URL, replace `PASTE_KEY_HERE` with your Claude API key from [platform.claude.com](https://platform.claude.com/). If you skip this, it asks for the key each time.

## Use it

Open a page and click the bookmark. Drag the box by its top bar. **Again** rereads the page, and **Close** or a page refresh removes it.

## Good to know

- Each click sends the page's text to Anthropic and is billed to your API account.
- The site you run it on could read your key. Use a separate key with a low spending limit, on sites you trust.
- Never upload the bookmark with your key in it.
- It reads text, not pictures. Some sites block it from reaching Claude.
- Answers can be wrong, so check them.
