# Lore


The "Rovare" have since the days of Astrid Lindgren adopted a coded way of speaking regular Swedish called "Rovarsprak". Since then, they no longer understand regular Swedish, and are in desperate need of a useful translation device. I was contracted by the "Rovare" to construct a program which can provide translations for them, I recieved instructions in four parts:

1. Translate Swedish to Rövarspråk using the `-m` flag. The translated message should be printed to stdout.
2. Save messages and translations to files with `--in` for input and `--out` for output.
3. Translate from Rövarspråk back to Swedish using the `-r` flag.
4. Daemonize the program with `--daemonize` so it can translate input to output files when signaled.

# Setup instructions


**This script only works on UNIX based systems**
1. Clone the repo, cd into the folder
2. Make the script executable:
```bash
chmod +x rovarsprak
```
3. Make sure you have **Python 3** installed:
```bash
python3 --version
```
4. Have fun translating!

## Usage


The following options are supported:
  `-m "message"` -> Translates a message provided directly on the command line from Swedish to Rovarsprak.
  `--in INPUT_FILE` and `--out OUTPUT_FILE` -> Specify an input and output file for translation.
  `-r` -> Reverses the translation, translates from Rovarsprak to Swedish.
  `--daemonize` -> Runs the script as a daemon. Please note that only file based translation is available in daemon mode.

## Test by running these commands and compare output:

**Translate a direct message:**
```bash
./rovarsprak -m "Ahoy matey"
# Output:
Ahohoy momatotey
```

**Translate from file:**
```bash
./rovarsprak --in svenska --out rovar
cat svenska
# Output:
Du ska ga pa plankan
cat rovar
# Output:
DoDu soskoka goga popa poplolanonkokanon
```

**Reverse translation:**
```bash
./rovarsprak -r --in rovar --out svenska
cat svenska
# Output:
Akta sa du inte blir kolhalad
cat rovar
# Output:
Akoktota sosa dodu inontote bobloliror kokololhohaloladod
```

**Run as a daemon and trigger translation with SIGHUP:**

```bash
./rovarsprak --daemonize --in svenska --out rovar
cat svenska
# Output:
jag ar en daemon
cat rovar
# Output: Nothing, it's empty.
kill -SIGHUP `pidof rovarsprak`
# pidof on Linux only; on others find PID with `ps aux | grep rovarsprak` instead
cat rovar
# Output:
jojagog aror enon dodaemomonon
```
