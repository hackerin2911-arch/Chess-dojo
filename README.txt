CHESS DOJO (offline) - how to run
=================================
Browsers block the engine if you double-click index.html, so serve the folder:

Laptop (Windows/Mac/Linux, needs Python):
  1. Unzip, open a terminal in the folder
  2. python -m http.server 8000
  3. Open http://localhost:8000
  To use it on your phone on the same Wi-Fi, open http://<laptop-IP>:8000

Phone-only, free: upload this folder to GitHub Pages or Netlify (both free),
open the link once, and it loads from your phone.

Included: Stockfish 19 (GPLv3, see Copying-Stockfish-GPLv3.txt),
chess.js (BSD), Lichess opening names (CC0).
