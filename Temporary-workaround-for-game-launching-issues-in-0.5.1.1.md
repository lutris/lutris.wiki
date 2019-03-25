**If you are affected** by an issue introduced in 0.5.1.1 release that prevents launching of Wine games, simply execute this one-liner command:
```
sudo sed -i '743,745 {s/^/#/}' /usr/lib/python3*/*-packages/lutris/runners/wine.py
```