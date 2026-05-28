# 🌀 SevenRooms Redirect Page

This project creates a simple **redirect page** that automatically sends visitors to the correct **SevenRooms reservation link** for all your restaurants.  

When someone opens the page, they’ll see a loading spinner for half a second, then get redirected to the combined SevenRooms booking URL.

---

## 📋 How It Works
1. The page fetches a **Google Sheet** you control.  
2. That sheet contains a list of restaurant names (exactly as they appear in SevenRooms).  
3. The script builds one long SevenRooms URL with all those names joined together.  
4. Visitors are redirected to that URL automatically.

---

## 🛠 Updating the Restaurants
To add or remove restaurants, you **only need to edit the Google Sheet**:

- Open the shared Google Sheet.  
- Add a new row in the first column.  
- Enter the **store NAME exactly as it appears in SevenRooms, but remove all spaces and all lowercase**.  
- Save — that’s it!  

The redirect page will automatically update the next time someone visits.

---

## ✅ Example
If your new restaurant in 7rooms is Hidden Gem Group,
enter hiddengemgroup into a new row

| Store Name (7Rooms) |
|----------------------|
| flatironsteakifc     |
| flatironsteaksheungwan |
| thelasagnafactory    |

After inserting hiddengemgroup...

| Store Name (7Rooms) |
|----------------------|
| flatironsteakifc     |
| flatironsteaksheungwan |
| thelasagnafactory    |
| hiddengemgroup    |

---

## ✅ Example
If your sheet looks like this:

| Store Name (7Rooms) |
|----------------------|
| flatironsteakifc     |
| flatironsteaksheungwan |
| thelasagnafactory    |

The page will generate this URL:

```
http://www.sevenrooms.com/explore/hiddengemgroup/reservations/create/search/?venues=flatironsteakifc,flatironsteaksheungwan,thelasagnafactory
```

…and redirect visitors straight there.

---

## 🔒 Notes
- The Google Sheet is **read‑only when published** — only people with edit access can change it.  
- No code changes are needed when adding restaurants; just update the sheet.  
- The spinner is only for looks — it shows while the redirect is being prepared.

---

Would you like me to also add a **step‑by‑step “How to publish the Google Sheet as CSV” guide** inside the README, so non‑technical staff can follow it without needing to know anything about Google Sheets settings?
