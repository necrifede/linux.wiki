all next items were taken from youtube video:  https://www.youtube.com/watch?v=JE1ebtthSQE

* [00:31](https://www.youtube.com/watch?v=JE1ebtthSQE&t=31s)  Midnight Commander
* [04:32](https://www.youtube.com/watch?v=JE1ebtthSQE&t=272s)  Zoxide - stack all visited dirs and makes more easy to visit
* [08:50](https://www.youtube.com/watch?v=JE1ebtthSQE&t=530s)  Zellij - mosaic - split consoles.
* [10:57](https://www.youtube.com/watch?v=JE1ebtthSQE&t=657s)  ncdu - improvement of `du` command (disk usage) 
* [12:50](https://www.youtube.com/watch?v=JE1ebtthSQE&t=770s)  tldr-pages - too long didn't read - a summary of man pages. `tldr -u` updates custom man pages.
* [14:44](https://www.youtube.com/watch?v=JE1ebtthSQE&t=884s)  Glances - like htop program. `glances -w` creates server of monitor system resources 
* [17:43](https://www.youtube.com/watch?v=JE1ebtthSQE&t=1063s)  Speedtest - test download internet bandwidth on console.

<details open>
<summary>Command:  <code>neofetch</code></summary>
Displays information about the current system 
</details>

<details open>
<summary>Command:  <code>stress</code></summary>
Add high load task to linux machine.

```shell
stress -c 16 -timeout 30
```
</details>

<details open>
<summary>Command: <code>tr</code></summary>
Translate or delete characters

```shell
$> echo "Hello World" | tr [a-z] [A-Z]
HELLO WORLD
$> echo "Hello World" | tr [:lower:] [:upper:]  # also :alpha: can be used
HELLO WORLD
```

```shell
$> tr  [a-z] [A-Z] < message.txt
HOLA MUNDO
```

```shell
$> echo "Hello World" | tr -d [a-z]
H W
```

Remove repetitive letters
```shell
$> echo "repitte" | tr -s "t"
repite
```

```shell
$> echo "wow! replacement!" | tr "!" "."
wow. replacement.
```


</details>
