# QR Code Redirect Page

This project is a simple webpage that helps us **redirect QR codes** to the latest reservation link.  
Whenever someone scans one of our printed QR codes, they’ll be sent to the correct booking page automatically.

## Quick Steps
1. Open `index.html`
2. Find the line with REROUTE_TO_URL
3. Replace the link inside "..."
4. Save and push to GitHub

## How it works

- When you scan a QR code, it opens this webpage.
- The page shows a spinning circle for half a second.
- Then it **redirects you** to the reservation link we set.

That’s it! Super simple.

## Updating the reservation link

Sometimes we need to change where the QR codes send people.  
Here’s how to do it:

1. Open the file called `index.html`.
2. Look for this line in the code:
`
const REROUTE_TO_URL = "https://www.sevenrooms.com/explore/hiddengemgroup/reservations/create/search/?venues=..."
`
3. Replace the link inside the quotes (`"..."`) with the new reservation link.
4. Save the file.
5. Push the changes to GitHub.

Now all QR codes will send people to the new link!

## Example

If we want all QR codes to go to **https://steak-king.com**,  
we change the line to:

`
const REROUTE_TO_URL = "https://steak-king.com"
`

## Notes

- The spinner is just for looks — it makes the page feel smoother while redirecting.
- The redirect happens after **0.5 seconds**.
- No technical knowledge is needed: just copy and paste the new link into the file.

## Why this is useful

- We don’t need to reprint QR codes every time the reservation link changes.
- One quick update here keeps all QR codes working.
- It saves time and avoids confusion for customers.

✨ That’s all! Easy to use, easy to update, and customer‑friendly.
