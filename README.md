# MOTO·LOG

A personal motorcycle app that plans rides, scores the week's riding weather and keeps maintenance on schedule. One HTML file, no build step, no server.

- **Today:** the best day to ride this week, your odometer, what service is due, and rides on your list.
- **Garage:** a service schedule with due-soon and overdue flags and service history. Some models get the manufacturer's schedule built in; others start with a generic one you can edit.
- **Rides:** places you want to ride. Give each a location and it gets its own forecast.
- **Weather:** a 0–100 ride score for each place and day, based on your own limits for temperature, rain, wind, gusts and wet morning roads.
- **Fun score:** rate each ride 1–5 for curves, scenery, quiet roads and road surface, and weight what matters to you. The app combines it with that place's weather (60% weather, 40% fun, with a weekend-traffic penalty if flagged) to pick the **best ride this week**.
- **Hourly + daylight:** tap any day for its rideable window, rain times, temperature range, wind and sunrise to sunset.
- **Log + stats:** logging a ride adds its km to the odometer. The Log tab shows km per month, totals, average and longest ride, and the routes you ride most.

Weather comes from [Open-Meteo](https://open-meteo.com), which is free and needs no API key.

## Run it on GitHub Pages

1. Create a new repository on GitHub, for example `moto-log`. It can be public, because your data never goes in the repo.
2. Upload `index.html` and this `README.md`: **Add file → Upload files → Commit**.
3. Go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch** and **Branch: main, / (root)**, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/moto-log/`.
5. On your phone, open that link and use **Add to Home Screen** so it opens like an app.

## Sync your PC and phone (private)

Your data is kept in a **secret gist** on your GitHub account. Secret gists don't show up in search or on your profile, but anyone who has the exact link can read one. The repo stays free of personal data.

1. On GitHub go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Give it a name ("Moto app") and an expiry. Under **Account permissions**, set **Gists: Read and write**. Nothing else is needed.
3. Copy the token. In the app, go to **Settings → Set up sync** and paste it.
4. Do the same on your other devices with the same token. They find the same gist and stay in sync.

The token is stored only in that browser. If you lose a device, delete the token on GitHub.

## Asking an AI about it

Every save also writes `SUMMARY.md` into the gist. It's a plain-English rundown of the best ride day, service due, rides on your list and recent rides. Share the gist link with your AI assistant and ask "what's the best day to ride this week?" or "is anything due on the bike?". The forecast in the summary is as fresh as the last time you opened the app.

## Notes

- **Several vehicles:** add another motorcycle or a car from the switcher at the top. Each has its own odometer, service schedule, history and log; cars start with a generic car schedule.
- **Your own schedule:** add services one at a time (**＋ Add service**: name, every X km and/or months), or import a list. Tap **Copy AI prompt**, give it to any AI along with your owner's manual PDF, and paste the reply into **Import list**.
- **Warnings:** once a service has a "last done", the app warns you before it's due. By default that's 10% of the interval (at least 300 km) or 30 days; set your own lead in Settings. Keep the odometer current by logging rides or tapping **Update km**.
- On first open, the app asks for your bike and home area. They're stored only in your browser and, if you turn on sync, in your own secret gist. Nothing personal is in this repository.
- Data stays in the browser until you turn on sync. Use **Settings → Copy data** for a backup.
