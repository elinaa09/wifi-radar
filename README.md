# WiFi Radar

A web page that shows the WiFi networks around you, live. You are at the centre of a radar, and each dot is a nearby network.

It also has a network list, signal trend graphs, a channel congestion chart, and dark mode.


<img width="1116" height="1236" alt="image" src="https://github.com/user-attachments/assets/b74bd20f-842b-435e-9138-42138de57137" />



<img width="1108" height="1227" alt="image" src="https://github.com/user-attachments/assets/bf80dcc5-58b8-4ba8-b13b-3ca8e8d7745a" />


# Run it

You need Python 3.8+ and a browser. Real scans need Linux with NetworkManager (`nmcli`).


python3 wifi-analyzer/server.py


Then open http://localhost:8000

No Linux? Use fake networks instead:

python3 wifi-analyzer/server.py --demo


Press `Ctrl+C` to stop. Don't open `index.html` by double-clicking, because the page needs the server.

# Folders

- `wifi-analyzer/server.py` - scans WiFi and serves the page
- `os and page/` - `index.html`, `style.css`, `app.js`

# Good to know

- Speed is the router's maximum, not your internet speed.
- Distance and range are rough estimates.
- On the radar, only the distance from the centre means something, not the direction.
