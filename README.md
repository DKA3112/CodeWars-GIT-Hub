<div align="center">

# 🤖 CodeWars v1: Virus Wars

![CodeWars logo](logo.jpeg)

![Python](https://img.shields.io/badge/Python-3.8-3776AB?style=flat-square&logo=python&logoColor=white)
![pygame](https://img.shields.io/badge/pygame-2.0.1-0F6E56?style=flat-square)

</div>

Code for **CodeWars v1: Virus Wars**, a bot-programming contest. Two teams, red and blue, each write a script that controls their robots. The robots move around a grid, collect resources and defend their base, and the game engine runs both scripts against each other in a pygame window.

The official game rules and function reference are in the [contest documentation](https://www.notion.so/CodeWars-v1-Virus-Wars-89501f96c23d484cbdea9c76227a61d5).

## Files

| File | Role |
|---|---|
| `main.py` | Game engine: map, turns, rendering |
| `robot.py`, `base.py`, `collectible.py` | Game objects |
| `scriptred.py`, `scriptblue.py` | The two team strategies |
| `*.png`, `*.jpeg` | Sprites and assets |

## Run it

```bash
pip install -r requirements.txt
python main.py
```

Edit `scriptred.py` or `scriptblue.py` to try a different strategy.
