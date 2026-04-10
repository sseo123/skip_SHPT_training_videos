# SHPT Training Videos

## Problem
Assuming you've completed this training before at a previous workplace, you already know the content well and don't want to sit through 2 hours of the same information again. You have to keep watching the screen, waiting for the slide/video to end, then click next, only to repeat this 130+ times.

## Solution
1. Open the browser console
2. Click the **Console** tab
3. Paste and run the following code:

```js
setInterval(() => {
  [...document.querySelectorAll('button, a')].find(el => el.textContent.trim().includes('NEXT'))?.click()
}, 4000)
```

To stop it, refresh the page.

## Limitations
When the video presents a True/False question, you must answer manually. 
